<p align="center"><img src="assets/banner.svg" alt="AWS EC2: The Instance That Leaked Its Keys" width="100%"></p>

| | |
|-|-|
| **Time** | 75-90 min |
| **Cost** | a few cents (destroy it when you finish) |
| **You need** | An AWS administrator user (the IAM lab), the AWS CLI v2 configured for it, Python 3 and a terminal, and ssh |

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

**In short:** any program on an EC2 server can ask a special local address for the server's AWS credentials. You first use that trick yourself on your own server, then you close it.

| You start with | You finish with |
|----------------|-----------------|
| a Clippy server set up the old, unsafe way (IMDSv1, a role with too many rights) | the same server where that request fails, the role trimmed down, and a clean teardown |

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=977a7ee3" width="300" alt="A request to the metadata address returning credentials, then being refused"></p>

A security test broke into a Clippy server with one request: the app fetches any URL a user gives it, so the tester asked it for `http://169.254.169.254/...`, the **instance metadata service**, which hands out the server's IAM credentials to anything running on the server. This trick is called **SSRF**. In **Act 1** you repeat the attack on a server you own, so you see exactly how it works. In **Act 2** you close the hole in three layers.

> [!IMPORTANT]
> **Your mission**
> - Launch a Clippy server exactly the way it was launched that day (IMDSv1 allowed, a role that is too generous)
> - From inside it, read the role's credentials, then use them from your own laptop
> - Close the hole and prove from inside the server that the same request now fails
> - Tear everything down and prove it

**Time:** 75-90 min | **Cost:** a few cents | **You need:** an AWS administrator user, the AWS CLI v2 configured for it, Python 3, ssh, curl and a terminal. The lab uses your default VPC.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Words you will meet

| Word | In plain words |
|------|----------------|
| **EC2** | a virtual server in AWS |
| **instance metadata service (IMDS)** | a small web service every EC2 server can reach at `169.254.169.254`, from inside only. It tells the server about itself, including the **temporary credentials of its role** |
| **instance role** | an IAM role attached to a server, so programs on it can call AWS without any key file |
| **SSRF** | "server-side request forgery": tricking a server into making a request for you, for example to its own metadata address |
| **IMDSv1 / IMDSv2** | the old way (one plain GET) and the new way (a `PUT` first, to get a token, then a `GET` with the token) |
| **hop limit** | how many network hops the token answer may travel. At 1 it cannot leave the server |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Launch the vulnerable server

1. **Fork** this repository, clone it, and read `setup.sh` before you run it: it creates a key pair, a role, a security group and the server. Notice the line with `--metadata-options` and the role policy it attaches.
2. Run it and note the address it prints:

```bash
./setup.sh
```

Run it **without** `sudo`.

Clippy installs itself in a minute or two (`http://<ip>/healthz`).

> [!NOTE]
> **Note** Everyone on the course shares one AWS account, so the script adds **your handle** (your IAM user name, shortened) to every name and tag: the key pair, the role and the security group are all called `...-<handle>`. It prints your handle first. Never touch resources that carry someone else's.

> [!NOTE]
> **Think** `setup.sh` opened SSH to *your public IP only* (`/32`). What would have been wrong with `0.0.0.0/0`? What breaks the day your address changes, and how do you fix it without opening the world?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Act 1 - Be the attacker

<p align="center"><img src="assets/gifs/recon.gif?v=50c1319d" width="640" alt="Terminal recording: the vulnerable server with HttpTokens optional and hop limit 2, and its role carrying AmazonS3ReadOnlyAccess"></p>

SSH into the server:

```bash
ssh -i clippy-imds.pem -o IdentitiesOnly=yes ubuntu@<ip>
```

From **inside** the server, ask the metadata service who you are. First the old way (IMDSv1: a plain GET):

```bash
curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/
curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/<role-name-from-the-line-above>
```

The first call prints the **name** of the role (one line); the second prints a JSON document with `AccessKeyId`, `SecretAccessKey`, `Token` and an `Expiration`. Copy those three values **out of the server** and use them from your own laptop, in a shell where you export them (the `Token` goes into `AWS_SESSION_TOKEN`):

```bash
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
export AWS_SESSION_TOKEN=...
```

Then ask AWS who you are:

```bash
aws sts get-caller-identity
aws s3 ls
```

You are now "the server", from anywhere in the world, until the credentials expire (they last a few hours, so a command that fails later with `ExpiredToken` is normal, not a bug). Unset the variables:

```bash
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN
```

> [!NOTE]
> **Note** **Why unset?** The AWS CLI uses these environment variables **before** your own login (`aws configure`). While they are set, every `aws` command in that terminal runs as the server's role, not as you: later steps fail with `AccessDenied` (or `ExpiredToken` after a few hours), and so does `./teardown.sh`. `unset` removes them, so the CLI goes back to your user: check with `aws sts get-caller-identity`. It does **not** cancel the keys: a copy stolen by someone else keeps working until it expires.
>
> **And the session token?** A role's keys are temporary, so they come in three parts. The key ID and secret alone are rejected: AWS also needs the `Token`, as `AWS_SESSION_TOKEN`.

> [!NOTE]
> **Think** What could the attacker do with the role as it was created (`AmazonS3ReadOnlyAccess`)? What if the developers had given the role `AdministratorAccess` "to make it work"?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Act 2 - Close the hole (three layers)

1. **Require IMDSv2** and set the **hop limit to 1**:

```bash
aws ec2 modify-instance-metadata-options --instance-id <id> \
  --http-tokens required --http-put-response-hop-limit 1 --http-endpoint enabled
```

IMDSv2 needs two requests: a `PUT` that returns a short-lived token, then the `GET` with that token in a header. A simple SSRF bug that can only make a `GET` cannot do the first step. The hop limit stops a container or a proxy one network hop away from reaching the service at all.

2. **Take away what the role does not need.** Clippy needs no S3 access at all in this lab: detach `AmazonS3ReadOnlyAccess` from your role (`clippy-imds-role-<handle>`; console or CLI). If it needed one bucket you would write an inline policy for that bucket only.

3. Prove it from inside the server:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://169.254.169.254/latest/meta-data/iam/security-credentials/     # 401
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/     # works
```

> [!NOTE]
> **Think** Why do the AWS SDKs and the CLI keep working on the same server? (They do the `PUT` for you.) What would break if you had set the hop limit to 1 on a server that runs your app in Docker containers? When would you set it to 2 on purpose?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=72acc1fe" width="640" alt="Terminal recording: verify.sh attacking the server from inside, IMDSv1 refused with 401 and IMDSv2 still working, ending with ALL CHECKS PASSED 12 of 12"></p>

```bash
./verify.sh
```

It reads the real server (metadata options, role, security group) and, over SSH, **attacks it**: IMDSv1 must be refused with 401 and IMDSv2 must still work. Fix what is red and run it again until it ends with **ALL CHECKS PASSED**.

> [!TIP]
> **Stuck?** `Connection timed out` on SSH: your public IP changed; fix the security group rule (`aws ec2 authorize-security-group-ingress` with your new `/32`, then revoke the old one). The 401 never appears: the change takes a few seconds; wait and retry. Clippy does not answer: user data takes a minute or two on first boot.

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=8e6e1634" width="640" alt="Terminal recording: teardown.sh removing the server, security group, key pair and role, then verify-teardown.sh ending with TEARDOWN VERIFIED 5 of 5"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `./teardown.sh`. It terminates the server and deletes the security group, the key pair and the role. Then run `./verify-teardown.sh`.

Then run the proof:

```bash
./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `notes.md` with your commands and what you saw (optional)

**Questions to answer**

1. Paste the command and the (redacted) output that fetched the role credentials from `169.254.169.254` with IMDSv1. Which three values did you get and what could you do with them from your laptop?
2. Paste the `aws ec2 modify-instance-metadata-options` you used and the failed request afterwards. What is different about an IMDSv2 request, and why does a simple SSRF bug usually fail against it?
3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.
4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->

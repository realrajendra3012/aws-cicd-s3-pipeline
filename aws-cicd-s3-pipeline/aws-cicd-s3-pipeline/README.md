# CI/CD Pipeline: GitHub to Amazon S3 with AWS CodePipeline

A **Continuous Integration / Continuous Delivery (CI/CD)** pipeline that deploys a static website automatically. I push a change to GitHub, and **AWS CodePipeline** copies the new files into an **Amazon S3** bucket. The live website updates in about a minute, with no manual upload.

The website itself (the ApexIT business site) lives in a separate repo: [apexit-static-website](https://github.com/realrajendra3012/apexit-static-website). This repo documents the pipeline that deploys it.

> Live site (HTTP only, S3 website endpoints do not support HTTPS): http://apexitservices-web.s3-website-ap-southeast-2.amazonaws.com
> The link may be offline if I have deleted the resources to avoid costs.

![Architecture](architecture.svg)

---

## What it does

1. I commit a change to the `main` branch on GitHub.
2. The **GitHub App** (installed through **AWS CodeConnections**) tells CodePipeline that something changed.
3. The **Source** stage downloads the repo.
4. The **Deploy** stage extracts the files and copies them into the S3 bucket.
5. Visitors see the updated page.

There is no Build or Test stage on purpose. The site is plain HTML, so there is nothing to compile.

## Tech used

| Service | Role in this project |
|---|---|
| GitHub | Hosts the website code and starts the pipeline |
| AWS CodeConnections | Secure link between AWS and GitHub (GitHub App, not a password or token) |
| AWS CodePipeline (V2) | Runs the Source and Deploy stages |
| Amazon S3 | Stores the site and serves it with static website hosting |
| AWS IAM (Identity and Access Management) | Service role for the pipeline, with a least-privilege inline policy |

**Region:** Asia Pacific (Sydney), `ap-southeast-2`

## Pipeline settings

| Setting | Value | Why |
|---|---|---|
| Pipeline type | V2 | Current version, recommended by AWS |
| Execution mode | Superseded | A newer commit replaces an older run that is still waiting |
| Service role | New service role | Gets only what this pipeline needs |
| Source provider | GitHub (via GitHub App) | Safer than the old OAuth app method |
| Output artifact format | CodePipeline default | No git history needed for a static site |
| Trigger | On source code change (`main`) | Makes the pipeline automatic |
| Build and Test | Skipped | Plain HTML, nothing to build |
| Deploy provider | Amazon S3 | Copies the files to the website bucket |
| Extract file before deploy | **On** | Without it, S3 receives one `.zip` instead of the site files |
| Canned ACL | None | ACLs (Access Control Lists) are disabled on the bucket |

## Build steps with screenshots

### 1. Connect AWS to GitHub
Installed the **AWS Connector for GitHub** app and created a connection named `github-apexit`. Status: **Available**.

| GitHub App installed | Connection available |
|---|---|
| ![GitHub app](docs/01-github-app-installed.png) | ![Connection](docs/02-connection-available.png) |

### 2. Create the pipeline
Custom pipeline named `apexit-site-pipeline`, V2, Superseded, new service role. The Source stage uses the GitHub App connection, the `apexit-static-website` repo and the `main` branch.

| Pipeline settings | Source stage |
|---|---|
| ![Settings](docs/03-pipeline-settings.png) | ![Source](docs/04-source-stage.png) |

### 3. Create the website bucket
A new S3 bucket in the same account and region as the pipeline, with static website hosting on and a public-read bucket policy (see [`policies/`](policies/)). It starts empty. The pipeline fills it.

![New empty bucket](docs/05-new-bucket-empty.png)

### 4. Give the pipeline permission to write to the bucket
An inline IAM policy on the pipeline's service role allows only `s3:PutObject`, `s3:ListBucket` and `s3:GetBucketLocation` on this one bucket. See [`policies/pipeline-s3-deploy-policy.json`](policies/pipeline-s3-deploy-policy.json).

![IAM inline policy](docs/06-iam-inline-policy.png)

### 5. First run
Both stages succeeded.

![First run succeeded](docs/07-first-run-succeeded.png)

## Test: edit on GitHub, watch the site update

I edited the hero heading text in `index.html` and committed to `main`. I did not touch S3.

**Before**

![Site before](docs/08-site-before.png)

**The commit**

![Commit diff](docs/09-github-commit-diff.png)

**The pipeline started by itself.** The run shows my commit message as its trigger, and it succeeded.

![Triggered by commit](docs/10-pipeline-triggered-by-commit.png)

**After** (hard refresh)

![Site after](docs/11-site-after.png)

## Problem I hit and how I fixed it

| What happened | Cause | Fix |
|---|---|---|
| Deploy stage failed with `AccessDenied` for `s3:PutObject` | The pipeline and the bucket were in **two different AWS accounts**. A pipeline can't write into another account's bucket unless that bucket's policy allows it. | Created a new bucket in the **same account** as the pipeline and added a least-privilege inline policy for that bucket only. |

Lesson: when S3 says `AccessDenied` to a pipeline, check **which account owns the bucket** before touching policies.

## Security choices

- **GitHub App instead of a personal token or password.** No long-lived secret is stored in AWS or in this repo.
- **Least privilege.** The pipeline role can write only to one bucket, with three actions. I did not use `AdministratorAccess` or `AmazonS3FullAccess`.
- **Public bucket by design, for now.** A website bucket must be readable by everyone, so Block Public Access is off and the bucket policy allows `s3:GetObject` only. The planned CloudFront step makes the bucket private again.
- **No keys or secrets in this repo.** Screenshots were cropped and blurred for account IDs and session names.

## SAA-C03 concepts this practises

AWS Certified Solutions Architect Associate (SAA-C03) topics covered in this project:
- IAM roles, inline policies and least privilege
- S3 static website hosting, bucket policies, Block Public Access, Object Ownership (ACLs disabled)
- Why a cross-account request fails without a resource policy
- The AWS developer tools family (CodePipeline for the workflow, CodeBuild and CodeDeploy for build and deploy, which this project does not need)
- Regional resources and keeping related services in the same region

## What I would add next

- **HTTPS and a private bucket:** put Amazon CloudFront in front, using Origin Access Control (OAC)
- **A test stage** with AWS CodeBuild, such as an HTML check, before deploy
- **Notifications** when a run fails (Amazon SNS, Simple Notification Service)
- **Infrastructure as code** (AWS CloudFormation or Terraform) so the whole setup can be recreated from files

## Clean up

When I'm done, I delete the resources in this order to avoid costs:
1. The pipeline `apexit-site-pipeline`
2. Its artifact bucket (named `codepipeline-ap-southeast-2-...`)
3. The website bucket `apexitservices-web` (empty it first)
4. The connection `github-apexit`
5. The pipeline's IAM role and its inline policy

## Repo layout

```
aws-cicd-s3-pipeline/
├── README.md
├── architecture.svg
├── policies/
│   ├── pipeline-s3-deploy-policy.json    # inline policy on the pipeline role
│   └── bucket-policy-public-read.json    # public-read policy on the website bucket
└── docs/                                 # screenshots
```

## Author

**Rajendra Basnet**, System and Network Engineer, Sydney. Studying for the AWS Certified Solutions Architect Associate (SAA-C03). GitHub: [realrajendra3012](https://github.com/realrajendra3012)

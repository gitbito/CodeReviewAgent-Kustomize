<!-- PROJECT SHIELDS -->

[![Visit bito.ai][bito-shield]][bito-url]
[![Issues][issues-shield]][issues-url]

<!-- PROJECT LOGO -->
<br />
<div align="center">

<h3 align="center">Bito AI Code Review Agent (Kustomize)</h3>

  <p align="center">
    Self-hosted Bito AI Code Review Agent for Amazon EKS.
    <br />
    <a href="docs/EKS_DEPLOYMENT_GUIDE.md"><strong>Read the EKS deployment guide »</strong></a>
    <br />
    <br />
    <a href="https://github.com/gitbito/CodeReviewAgent-Kustomize/releases">Releases</a>
    ·
    <a href="https://docs.bito.ai/">Explore the docs</a>
    ·
    <a href="https://bito.ai/">Learn more</a>
  </p>
</div>

<br />

> Looking for the GitHub Action or the command-line Code Review Agent? See **[gitbito/CodeReviewAgent](https://github.com/gitbito/CodeReviewAgent)**. That repository is MIT-licensed; this one is proprietary (see [LICENSE.md](LICENSE.md)).

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of contents</summary>
  <ol>
    <li><a href="#1-overview">Overview</a></li>
    <li><a href="#2-before-you-begin">Before you begin</a></li>
    <li><a href="#3-installation">Installation</a></li>
    <li><a href="#4-licensing">Licensing</a></li>
    <li><a href="#5-container-images">Container images</a></li>
    <li><a href="#6-day-2-operations">Day-2 operations</a></li>
    <li><a href="#7-troubleshooting">Troubleshooting</a></li>
    <li><a href="#8-known-limitations">Known limitations</a></li>
    <li><a href="#9-support--contact">Support & contact</a></li>
  </ol>
</details>

<br />

<!-- Overview -->

## 1. Overview

Bito's **AI Code Review Agent** reviews your pull requests with the full context of your codebase and posts its comments in your Git provider. This repository delivers it as a **Kustomize package** for your own Amazon EKS cluster.

You keep your settings in an overlay in your own Git repository, store credentials in AWS Secrets Manager, and give Bito access to Amazon Bedrock through an IAM role. No access key or password is ever written to your repository.

Each [release](https://github.com/gitbito/CodeReviewAgent-Kustomize/releases) carries the package, its checksum and its signature. The [EKS deployment guide](docs/EKS_DEPLOYMENT_GUIDE.md) walks through every step.

### What you deploy

Everything runs in one namespace. The examples use `bito`.

| Workload | Kind | Role |
|---|---|---|
| `web-ui` | Deployment | The Bito web app. It's the only service you expose: it forwards API calls to the other services. |
| `integration-service` | Deployment | Connects to your Git provider, receives its webhooks, and starts a review for each pull request |
| `cra` | Deployment | Coordinates the code reviews |
| `llm-gateway` | Deployment | Sends every model request to Amazon Bedrock. The only pod that needs AWS access. |
| `auth-service` | Deployment | Sign-in, users and the license |
| `analytics`, `adaptive-learning` | Deployments | Review metrics, and learning from your team's feedback |
| `embeddings-ollama` | Deployment | A small text-embedding model, run in the cluster, that groups similar review comments |
| `platform-chart-mysql`, `-redis`, `-kafka`, `-qdrant` | StatefulSets | MySQL 8.4, Redis 7.2, Kafka 4.3 and Qdrant 1.15, included in the package |
| `platform-chart-mysql-init` | Job | Sets up the databases and accounts. Runs on every deploy and is safe to repeat. |
| `cra-review-<id>` | Job, one per review | Reviews one pull request, posts the comments, and exits |

### Choose your options

Decide these before you start. The example overlay in the package is already set up for the default of each.

| Decision | Options | Default |
|---|---|---|
| Bedrock identity | EKS Pod Identity or IRSA | EKS Pod Identity |
| Secrets | AWS Secrets Manager, or Kubernetes Secrets you create yourself | Secrets Manager |
| Ingress | Your ingress controller, your own route, or a load balancer without an ingress controller | Your ingress controller |
| License | Fetched from your Bito License Server, or activated in the web app with a key from Bito | Activated in the web app |
| First administrator | A named address, or the first person to sign in with an emailed code | A named address |
| Email service | None, your SMTP relay, or SendGrid | None |
| Images | Docker Hub, or your own registry | Docker Hub |

* * *

<!-- Before you begin -->

## 2. Before you begin

Put these in place before the first deploy. The guide's [Before you begin](docs/EKS_DEPLOYMENT_GUIDE.md#before-you-begin) says what happens if each one is missing.

### **System requirements**

| Item | Requirement |
|---|---|
| Kubernetes | 1.28 or later |
| Nodes | amd64 (x86-64) or arm64 (Graviton). Every image is published for both; Bito has validated this release on amd64. |
| Capacity | About 8 vCPU and 32 GiB free for the services, plus 2 to 4 vCPU and 4 to 8 GiB for each review running at the same time |
| Pod Security | The namespace must allow the `baseline` level |

### **Tools on your workstation**

| Tool | Used for |
|---|---|
| `kubectl` 1.27 or later | Building and applying the overlay |
| bash | The package's scripts (bash 3.2, the macOS default, works) |
| AWS CLI v2 | The IAM roles, the Pod Identity association and the secret |
| `curl`, `sha256sum` or `shasum`, `gpg`, `tar` | Downloading, verifying and unpacking the package |
| `jq` | Reading the license status, and the admin recovery script |

### **Cluster add-ons and AWS resources**

| Needed when you use | Install or create |
|---|---|
| Every install | Permission to create Roles and RoleBindings in the namespace |
| Secrets Manager | External Secrets Operator 0.16.0 or later |
| EKS Pod Identity | The EKS Pod Identity Agent add-on |
| IRSA, and Secrets Manager | An IAM OIDC provider for the cluster |
| Every install | The Amazon EFS CSI driver and an EFS file system, and the Amazon EBS CSI driver |
| Every install | An ingress controller or a load balancer, a DNS name and a certificate |

### **Network access**

| From | To |
|---|---|
| Nodes | Docker Hub, unless you copy the images to your own registry |
| `llm-gateway` | The Bedrock runtime endpoint of your Region, and the EKS Pod Identity Agent or AWS STS |
| External Secrets Operator | AWS STS and Secrets Manager in your Region |
| `integration-service` and the review Jobs | Your Git server |
| `embeddings-ollama` | `registry.ollama.ai`, once, to download its model (about 275 MB) |

* * *

<!-- Installation -->

## 3. Installation

Each step links to the full instructions in the [EKS deployment guide](docs/EKS_DEPLOYMENT_GUIDE.md).

### Step 1- Download the package

Download the package, its checksum and its signature from this repository's [Releases](https://github.com/gitbito/CodeReviewAgent-Kustomize/releases), verify them, and unpack the package into your Git repository. Your Bito contact gives you the version.

```bash
VERSION=<VERSION>
BASE=https://github.com/gitbito/CodeReviewAgent-Kustomize/releases/download/$VERSION
curl -fLO $BASE/bito-code-review-agent-kustomize-$VERSION.tar.gz
curl -fLO $BASE/bito-code-review-agent-kustomize-$VERSION.tar.gz.sha256
curl -fLO $BASE/bito-code-review-agent-kustomize-$VERSION.tar.gz.asc
sha256sum -c bito-code-review-agent-kustomize-$VERSION.tar.gz.sha256
gpg --verify bito-code-review-agent-kustomize-$VERSION.tar.gz.asc bito-code-review-agent-kustomize-$VERSION.tar.gz
tar -xzf bito-code-review-agent-kustomize-$VERSION.tar.gz
cd bito-code-review-agent-kustomize-$VERSION
```

On a Mac without `sha256sum`, use `shasum -a 256 -c`. The signature check needs Bito's public signing key: ask your Bito contact for it. More in [Step 1](docs/EKS_DEPLOYMENT_GUIDE.md#step-1-download-the-package).

### Step 2- Create the overlay

Copy the example overlay, then set your host and Region in its `config.env` and `onprem-config.json`.

```bash
cp -r kustomize/overlays/customer-example kustomize/overlays/<SITE>
```

More in [Step 2](docs/EKS_DEPLOYMENT_GUIDE.md#step-2-create-the-overlay).

### Step 3- Provide secrets

Generate the secret's values, add the ones only you have, and create the secret `bito-cra/platform` in AWS Secrets Manager. Then set the role the External Secrets Operator uses in your overlay.

```bash
scripts/gen-secrets.sh --aws-secret bito-cra-platform.json
```

Clusters without an IAM OIDC provider, an existing ClusterSecretStore, and Secrets you create yourself are covered in [Step 3](docs/EKS_DEPLOYMENT_GUIDE.md#step-3-provide-secrets).

### Step 4- Configure storage

Create an EFS storage class `efs-sc` for the shared volumes and an EBS storage class `gp3` for the databases. See [Step 4](docs/EKS_DEPLOYMENT_GUIDE.md#step-4-configure-storage).

### Step 5- Configure ingress

Route `https://<HOST>` to the `web-ui` Service on port 80, with your ingress controller, your own route or a load balancer, and create the DNS record and certificate. See [Step 5](docs/EKS_DEPLOYMENT_GUIDE.md#step-5-configure-ingress).

### Step 6- Grant Bedrock access

Create the IAM role llm-gateway uses for Amazon Bedrock, with EKS Pod Identity or IRSA. See [Step 6](docs/EKS_DEPLOYMENT_GUIDE.md#step-6-grant-bedrock-access).

### Step 7- Configuration settings

Set the license and the first administrator in `config.env` before the first deploy, and optionally the email service, models, node placement and resources. See [Step 7](docs/EKS_DEPLOYMENT_GUIDE.md#step-7-configuration-settings).

### Step 8- Validate the overlay

```bash
kubectl kustomize kustomize/overlays/<SITE> | grep -n CHANGE_ME
```

No output means every placeholder is filled in. See [Step 8](docs/EKS_DEPLOYMENT_GUIDE.md#step-8-validate-the-overlay).

### Step 9- Deploy

```bash
scripts/kustomize-apply.sh kustomize/overlays/<SITE>
```

The script checks the overlay, applies it, and waits until every service is running. See [Step 9](docs/EKS_DEPLOYMENT_GUIDE.md#step-9-deploy).

### Step 10- Verify the deployment

```bash
kubectl -n bito get externalsecret
kubectl -n bito get pods
curl -sS https://<HOST>/auth/api/license/status | jq '{state, usable, reason, source, workspace_id, admin_email}'
```

All six ExternalSecrets are synced and every pod is running. See [Step 10](docs/EKS_DEPLOYMENT_GUIDE.md#step-10-verify-the-deployment).

### Step 11- Configure the platform

Open `https://<HOST>`, license the installation ([Licensing](#4-licensing)), sign in as the administrator, connect your Git provider, and open a pull request to see your first review. See [Step 11](docs/EKS_DEPLOYMENT_GUIDE.md#step-11-configure-the-platform).

* * *

<!-- Licensing -->

## 4. Licensing

Your installation is licensed for one Bito workspace. It gets its license in one of two ways:

| Option | How it works |
|---|---|
| **From your Bito License Server** | The installation fetches its license when it starts. Install the **[Bito License Server](https://github.com/gitbito/bito-license-kustomize)** first. |
| **Activated in the web app** (default) | The license screen shows an activation code. Send it to your Bito contact and paste the key they send back. |

The settings go in your overlay's `config.env`:

| Setting | Value |
|---|---|
| `licenseWorkspaceId` | Your Bito workspace ID. With a license server, the one it's licensed for, and the same as Bito AI Architect's if you run it. |
| `licenseEnvironment` | `production` |
| `licenseServerUrl` | Your license server's address, for example `https://license.<YOUR_DOMAIN>`. Empty: activated in the web app. |
| `licenseServerCaFile` | `/etc/bito/license-server-ca/ca.crt`, with the `license-server-ca` ConfigMap, when the license server uses a private CA |
| `licenseServerAllowHttp` | `true` (default) accepts an `http://` address; `false` accepts only `https://` |

With a license server, put its access key in the Secrets Manager secret as `license-server-access-key`. Each installation uses one slot of the license's install limit.

This prints `true` once the installation is licensed:

```bash
curl -sS https://<HOST>/auth/api/license/status | jq .usable
```

More in [License](docs/EKS_DEPLOYMENT_GUIDE.md#license).

* * *

<!-- Container images -->

## 5. Container images

The package pulls its images from Docker Hub: Bito's from `docker.io/bitoai`, plus MySQL, Redis, Apache Kafka, Qdrant, busybox and Ollama. The package's `VERSION` file lists each one with its tag. To run them from your own registry, copy them with all their architectures and add an `images:` entry for each to your overlay. See [Container images](docs/EKS_DEPLOYMENT_GUIDE.md#container-images).

* * *

<!-- Day-2 operations -->

## 6. Day-2 operations

| Task | How |
|---|---|
| Change a setting | Edit `config.env` or a patch and run `scripts/kustomize-apply.sh` again |
| Rotate a secret | Change it in Secrets Manager, copy it to the cluster, and restart what uses it |
| Restore administrator access | `scripts/admin-recovery.sh --email <address> kustomize/overlays/<SITE>` |
| Upgrade | Unpack the new package, copy your overlay into it, apply what `CHANGES.md` lists, and deploy |

Renewing the license, backups and uninstalling are in [Day-2 operations](docs/EKS_DEPLOYMENT_GUIDE.md#day-2-operations).

* * *

<!-- Troubleshooting -->

## 7. Troubleshooting

```bash
kubectl -n bito get pods
kubectl -n bito get externalsecret
kubectl -n bito logs deploy/llm-gateway | grep -E 'bedrock credentials mode|provider registered'
curl -sS https://<HOST>/auth/api/license/status | jq .
kubectl -n bito get jobs -w
```

The guide's [Troubleshooting](docs/EKS_DEPLOYMENT_GUIDE.md#troubleshooting) lists each symptom with its likely cause and what to check.

* * *

<!-- Known limitations -->

## 8. Known limitations

| Area | Limitation |
|---|---|
| Node architecture | The images are published for arm64 (Graviton), but Bito has validated this release on amd64 nodes only. |
| Pod Security | The pods meet the `baseline` level, not `restricted`. |
| Embeddings model | The embeddings model is downloaded from `registry.ollama.ai` the first time its pod starts. |

* * *

<!-- Support & contact -->

## 9. Support & contact

For more about the Code Review Agent, see our **[documentation](https://docs.bito.ai/)**. For help, email us at **[support@bito.ai](mailto:support@bito.ai)**.

<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->

[bito-shield]: https://img.shields.io/badge/Visit%20bito.ai-black.svg?style=for-the-badge&colorB=%232baaff
[bito-url]: https://bito.ai/
[issues-shield]: https://img.shields.io/github/issues/gitbito/CodeReviewAgent-Kustomize.svg?style=for-the-badge
[issues-url]: https://github.com/gitbito/CodeReviewAgent-Kustomize/issues

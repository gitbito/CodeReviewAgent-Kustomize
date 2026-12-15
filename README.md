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

Each [release](https://github.com/gitbito/CodeReviewAgent-Kustomize/releases) carries the package. The [EKS deployment guide](docs/EKS_DEPLOYMENT_GUIDE.md) walks through every step.

### What you deploy

Everything runs in one namespace, `bito`. To use another one, see [What you deploy](docs/EKS_DEPLOYMENT_GUIDE.md#what-you-deploy).

| Workload | Kind | Role |
|---|---|---|
| `web-ui` | Deployment | The Bito web app. It's the only service you expose: it forwards API calls to the other services. |
| `integration-service` | Deployment | Connects to your Git provider, receives its webhooks, and starts a review for each pull request |
| `cra` | Deployment | Coordinates the code reviews |
| `llm-gateway` | Deployment | Sends every model request to Amazon Bedrock, and by default the embedding requests too. The only pod that needs AWS access. |
| `auth-service` | Deployment | Sign-in, users and the license |
| `analytics`, `adaptive-learning` | Deployments | Review metrics, and learning from your team's feedback |
| `embeddings-ollama` | Deployment | Only with embeddings in the cluster (`self-hosted-embeddings`): a small text-embedding model that groups similar review comments. By default llm-gateway gets the embeddings from Amazon Bedrock, and this pod doesn't run. |
| `platform-chart-mysql`, `-redis`, `-kafka`, `-qdrant` | StatefulSets | MySQL 8.4, Redis 7.2, Kafka 4.3 and Qdrant 1.15, included in the package |
| `platform-chart-mysql-init` | Job | Sets up the databases and accounts. Runs on every deploy and is safe to repeat. |
| `cra-review-<id>` | Job, one per review | Reviews one pull request, posts the comments, and exits |

### Components and third-party services

Bito runs in your own Kubernetes cluster, in one namespace. The package includes its databases, and you provide the cluster and the services around it. No AWS service is fixed: each one depends on your cluster and your configuration.

Decide the options before you start. The example overlay in the package is already set up for the default of each. Expand a list for the details.

<details>
<summary><strong>Included in the package</strong>: MySQL, Redis, Apache Kafka and Qdrant</summary>

The package runs these in your cluster. You don't install them, and you don't run a separate database service. You provide the storage and the capacity.

| Component | Version | Required or optional | Used for | Default volume |
|---|---|---|---|---|
| MySQL | 8.4 | **Required** | The database of the Bito services: workspaces, users, rules and review history | 20 GiB |
| Redis | 7.2 | **Required** | The cache and in-memory store of the Bito services | 10 GiB |
| Apache Kafka | 4.3 | **Required** | Events between the Bito services | 30 GiB |
| Qdrant | 1.15 | **Required** | The vector database of `adaptive-learning`, which learns from your team's feedback | 50 GiB: 10 GiB of data and 40 GiB of snapshots |
| busybox | 1.36 | **Required** | Init containers only: a service waits for its databases, and Kafka prepares its data volume. No busybox pod stays running. | None |
| Ollama with the `nomic-embed-text` model (`bitoai/ollama-nomic`) | 0.40.12 | Optional | Embeddings in the cluster. Only when you don't get the embeddings from Amazon Bedrock. | None |

</details>

<details>
<summary><strong>What you provide</strong>: cluster, models, storage, secrets, ingress, registry and Git provider</summary>

Every installation needs each item marked **Required**. Where a row has more than one option, the first is the default of the example overlay, which is the set-up of this repository's guide on Amazon EKS.

| Need | Required or optional | Options | Used for |
|---|---|---|---|
| Kubernetes cluster | **Required** | Amazon EKS, or another Kubernetes cluster of version 1.28 or later | Runs the Bito services, the databases and the review Jobs |
| Model provider | **Required** | Amazon Bedrock with Anthropic Claude models, which `llm-gateway` reaches with an IAM role through EKS Pod Identity (default) or IRSA. Or the Anthropic API, with an API key. | The models that review your code |
| Embeddings | **Required** | Amazon Bedrock with Titan Text Embeddings V2, or Ollama in the cluster, which is included in the package | Finds duplicate review comments, and learns from your team's feedback |
| Block storage | **Required** | Amazon EBS with the Amazon EBS CSI driver, or another ReadWriteOnce storage class | The volumes of MySQL, Redis, Kafka and Qdrant |
| Shared storage | **Required** | Amazon EFS with the Amazon EFS CSI driver, another ReadWriteMany storage class, or the NFS provisioner included in the package | Review logs, cloned repositories, custom rules and review results |
| Secret store | **Required** | AWS Secrets Manager with the External Secrets Operator 0.16.0 or later, or Kubernetes Secrets you create yourself | The credentials of the installation |
| Ingress | **Required** | An ingress controller, such as the AWS Load Balancer Controller or ingress-nginx, or your own route | Routes `https://<HOST>` to the web app, the only service you expose |
| DNS name and TLS certificate | **Required** | A DNS record for your host and a certificate for it, for example from ACM | The address your users open |
| Container registry | **Required** | Docker Hub, or your own registry, such as Amazon ECR | The container images |
| Git provider | **Required** | GitHub.com or GitHub Enterprise Server, GitLab.com or GitLab self-managed, Bitbucket Cloud or Bitbucket Data Center | The pull requests Bito reviews |
| Email service | Optional | None (default), your SMTP relay, or SendGrid. With none, users sign in with a password, and the administrator gives each new member a temporary one. | Sign-in codes and invitations by email |
| License server | Optional | None (default): you activate the license in the web app, with a key from Bito. Or your Bito License Server. | Gives the installation its license when it starts |

With IRSA or Secrets Manager, the pods also call AWS STS.

> **Note**
> This repository's guide covers Amazon EKS with Amazon Bedrock, and Bito validated this release on that set-up: see [Validated configuration](docs/EKS_DEPLOYMENT_GUIDE.md#validated-configuration). For another cluster or another model provider, see the `README.md` in the package.

</details>

<details>
<summary><strong>What to plan for</strong>: capacity, volumes, backups, network access and the first administrator</summary>

| Topic | What to know |
|---|---|
| Capacity | The Bito services and their databases have a minimum that runs all the time. Reviews need capacity of their own: size it by your pull request volume. See [Cluster capacity](#cluster-capacity) and [Review capacity](#review-capacity). |
| Database volumes | Set their sizes before the first deploy. They can't be changed afterwards. See [Volume sizes](docs/EKS_DEPLOYMENT_GUIDE.md#volume-sizes). |
| Backups | The package doesn't take backups. Back up MySQL and Qdrant. See [Back up](docs/EKS_DEPLOYMENT_GUIDE.md#back-up). |
| Network access | The outbound connections of the installation are in [Network access](#network-access). |
| First administrator | Decide who it is before the first deploy: a named address (default), or the first person to sign in with an emailed code. See [First administrator](docs/EKS_DEPLOYMENT_GUIDE.md#first-administrator). |
| Tools | The tools for your workstation are in [Tools on your workstation](#tools-on-your-workstation). |

</details>

* * *

<!-- Before you begin -->

## 2. Before you begin

Put these in place before the first deploy. The guide's [Before you begin](docs/EKS_DEPLOYMENT_GUIDE.md#before-you-begin) says what happens if each one is missing.

### **System requirements**

| Item | Requirement |
|---|---|
| Cluster | Amazon EKS |
| Nodes | amd64 (x86-64) or arm64 (Graviton). Every image is published for both; Bito has validated this release on amd64. |
| Capacity | See [Cluster capacity](#cluster-capacity) for the services and [Review capacity](#review-capacity) for the reviews |
| Pod Security | The namespace must allow the `baseline` level |
| Git provider | GitHub.com or GitHub Enterprise Server, GitLab.com or GitLab self-managed, Bitbucket Cloud or Bitbucket Data Center |

### **Cluster capacity**

The minimum for the Bito services and their databases, which run all the time. Reviews need capacity of their own: see [Review capacity](#review-capacity).

| vCPU | Memory | Block storage (EBS `gp3`) | Shared storage (EFS) | Smallest node size |
|---|---|---|---|---|
| 8 | 32 GiB | 150 GiB | 100 GiB | 4 vCPU, 8 GiB |

> **Notes**
> - **Storage:** The package requests 110 GiB of block storage and 41 GiB of shared storage by default. The rest is headroom.
> - **Database volumes:** Set their sizes before the first deploy. They can't be changed afterwards. See [Volume sizes](docs/EKS_DEPLOYMENT_GUIDE.md#volume-sizes).

### **Review capacity**

Each review runs as its own Kubernetes Job and reserves 2 vCPU and 4 GiB. This capacity comes on top of the cluster minimum. Size it by your pull request volume, and add nodes to add capacity.

| Review node | Reviews at once | Reviews per hour | Minimum node disk |
|---|---|---|---|
| 8 vCPU, 16 GiB | 1 to 4 | 60 to 100 | 100 GiB SSD |
| **16 vCPU, 32 GiB** (suggested start) | 1 to 10 | 120 to 200 | 200 GiB SSD |

> **Notes**
> - **Sizing:** Divide the reviews in your busiest hour by the Reviews per hour of one node. Example: 500 reviews in the busiest hour need 3 to 5 nodes of 16 vCPU, 32 GiB.
> - **Reviews at once:** The default reservation fits 3 reviews on 8 vCPU and 6 on 16 vCPU. The high end of the range needs a smaller reservation: see [Review size](docs/EKS_DEPLOYMENT_GUIDE.md#review-size).
> - **Reviews per hour:** Large repositories sit at the low end of the range and small ones at the high end.
> - **At full capacity:** Further reviews wait and start as capacity frees up.
> - **Scale out:** For more reviews at once, add nodes instead of a larger node. Capacity adds up across nodes.
> - **Minimum node disk:** The disk that a node needs changes with your repositories. Estimate it as repository size × reviews at once × 1.25. Use an SSD with at least 3,000 IOPS and 125 MB/s.
> - **Placement:** By default a review runs on any node. Bito validated this release with the reviews on their own node group: see [Node placement](docs/EKS_DEPLOYMENT_GUIDE.md#node-placement).

### **Tools on your workstation**

| Tool | Used for |
|---|---|
| `kubectl` 1.31 or later | Building and applying the overlay |
| bash | The package's scripts (bash 3.2, the macOS default, works) |
| AWS CLI v2 | The IAM roles, the Pod Identity association and the secret |
| `curl`, `tar` | Downloading and unpacking the package |
| `jq` | Reading the license status, and the admin recovery script |

### **Cluster add-ons and AWS resources**

| Needed when you use | Install or create |
|---|---|
| Every install | Permission to create Roles and RoleBindings in the namespace |
| Secrets Manager | External Secrets Operator 0.16.0 or later |
| EKS Pod Identity | The EKS Pod Identity Agent add-on |
| IRSA (for Bedrock, or for the External Secrets Operator) | An IAM OIDC provider for the cluster. Without one, use EKS Pod Identity |
| Every install | The Amazon EFS CSI driver and an EFS file system, and the Amazon EBS CSI driver |
| Every install | An ingress controller or your own route, a DNS name and a certificate |

### **Network access**

| From | To |
|---|---|
| Nodes | Docker Hub, unless you copy the images to your own registry |
| `llm-gateway` | The Bedrock runtime endpoint of your Region (models, and embeddings by default), and the EKS Pod Identity Agent or AWS STS |
| External Secrets Operator | AWS STS and Secrets Manager in your Region |
| `integration-service` and the review Jobs | Your Git server |

* * *

<!-- Installation -->

## 3. Installation

Each step links to the full instructions in the [EKS deployment guide](docs/EKS_DEPLOYMENT_GUIDE.md).

### Step 1: Download the package

Download the package from this repository's [Releases](https://github.com/gitbito/CodeReviewAgent-Kustomize/releases) and unpack it into your Git repository. Your Bito contact gives you the version.

```bash
VERSION=<VERSION>
BASE=https://github.com/gitbito/CodeReviewAgent-Kustomize/releases/download/$VERSION
curl -fLO $BASE/bito-code-review-agent-kustomize-$VERSION.tar.gz
tar -xzf bito-code-review-agent-kustomize-$VERSION.tar.gz
cd bito-code-review-agent-kustomize-$VERSION
```

More in [Step 1](docs/EKS_DEPLOYMENT_GUIDE.md#step-1-download-the-package).

### Step 2: Create the overlay

Copy the example overlay, then set your host and Region in its `config.env` and `onprem-config.json`.

```bash
cp -r kustomize/overlays/customer-example kustomize/overlays/<SITE>
```

More in [Step 2](docs/EKS_DEPLOYMENT_GUIDE.md#step-2-create-the-overlay).

### Step 3: Provide secrets

Generate the secret's values, add the ones only you have, and create the secret `bito-cra/platform` in AWS Secrets Manager. Then set the role the External Secrets Operator uses in your overlay.

```bash
scripts/gen-secrets.sh --aws-secret bito-cra-platform.json
```

`internal-service-token` and `access-key-cache-signing-key` are required, and `access-key-cache-signing-key` must be at least 32 characters. The script generates both. An existing `bito-cra/platform` needs both before you upgrade.

Clusters without an IAM OIDC provider, an existing ClusterSecretStore, and Secrets you create yourself are covered in [Step 3](docs/EKS_DEPLOYMENT_GUIDE.md#step-3-provide-secrets).

### Step 4: Configure storage

Create an EFS storage class `efs-sc` for the shared volumes and an EBS storage class `gp3` for the databases. See [Step 4](docs/EKS_DEPLOYMENT_GUIDE.md#step-4-configure-storage).

### Step 5: Configure ingress

Route `https://<HOST>` to the `web-ui` Service on port 80, with your ingress controller or your own route, and create the DNS record and certificate. See [Step 5](docs/EKS_DEPLOYMENT_GUIDE.md#step-5-configure-ingress).

### Step 6: Grant Bedrock access

Create the IAM role llm-gateway uses for Amazon Bedrock, with EKS Pod Identity or IRSA. By default llm-gateway also uses the role for the embeddings, with Titan Text Embeddings V2: your Region must offer that model, and the role's policy must allow it. To keep the embeddings in the cluster, see [Embeddings](docs/EKS_DEPLOYMENT_GUIDE.md#embeddings). See [Step 6](docs/EKS_DEPLOYMENT_GUIDE.md#step-6-grant-bedrock-access).

### Step 7: Configuration settings

Set the license and the first administrator in `config.env` before the first deploy, and optionally the email service, models, node placement and resources. See [Step 7](docs/EKS_DEPLOYMENT_GUIDE.md#step-7-configuration-settings).

### Step 8: Validate the overlay

```bash
kubectl kustomize kustomize/overlays/<SITE> | grep -nE 'CHANGE_ME|<[A-Za-z_-]+>'
```

No output means every placeholder is filled in. See [Step 8](docs/EKS_DEPLOYMENT_GUIDE.md#step-8-validate-the-overlay).

### Step 9: Deploy

```bash
scripts/kustomize-apply.sh kustomize/overlays/<SITE>
```

The script checks the overlay, applies it, and waits until every service is running. See [Step 9](docs/EKS_DEPLOYMENT_GUIDE.md#step-9-deploy).

### Step 10: Verify the deployment

```bash
kubectl -n bito get externalsecret
kubectl -n bito get pods
curl -sS https://<HOST>/auth/api/license/status | jq '{state, usable, reason, source, workspace_id, admin_email}'
```

With Secrets Manager, all six ExternalSecrets are synced. Every pod is running. See [Step 10](docs/EKS_DEPLOYMENT_GUIDE.md#step-10-verify-the-deployment).

### Step 11: Configure the platform

Open `https://<HOST>`, license the installation ([Licensing](#4-licensing)), sign in as the administrator, connect your Git provider (GitHub, GitLab or Bitbucket, cloud or self-hosted), and open a pull request to see your first review. See [Step 11](docs/EKS_DEPLOYMENT_GUIDE.md#step-11-configure-the-platform).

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

The package pulls its images from Docker Hub: Bito's from `docker.io/bitoai`, including `ollama-nomic` (Ollama with the embeddings model inside, used only with embeddings in the cluster), plus MySQL, Redis, Apache Kafka, Qdrant and busybox. The package's `VERSION` file lists each one with its tag. To run them from your own registry, copy them with all their architectures and add an `images:` entry for each to your overlay. See [Container images](docs/EKS_DEPLOYMENT_GUIDE.md#container-images).

* * *

<!-- Day-2 operations -->

## 6. Day-2 operations

| Task | How |
|---|---|
| Change a setting | Edit `config.env` or a patch and run `scripts/kustomize-apply.sh` again |
| Rotate a secret | Change it in Secrets Manager, copy it to the cluster, and restart what uses it. Changing `access-key-cache-signing-key` signs every user out once. See [Rotate a secret](docs/EKS_DEPLOYMENT_GUIDE.md#rotate-a-secret). |
| Restore administrator access | `scripts/admin-recovery.sh --email <address> kustomize/overlays/<SITE>` |
| Upgrade | Unpack the new package, copy your overlay into it, apply what `CHANGES.md` lists, and deploy. From 1.2.10, read [From 1.2.10](docs/EKS_DEPLOYMENT_GUIDE.md#from-1210) before you deploy: check the two required secret values, decide whether to keep the coordinator gate on, and connect your GitHub integrations again afterwards. From an older release, read every section under [Upgrade](docs/EKS_DEPLOYMENT_GUIDE.md#upgrade) back to yours. |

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
| Embeddings on Bedrock | Bito has validated this release end to end with the embeddings in the cluster. Embeddings on Bedrock, the example overlay's default, were checked on one EKS cluster in `us-east-2`. |
| Failed embedding calls | When an embedding call to Bedrock fails, the review counts the finding as a duplicate and doesn't post it. llm-gateway logs `bedrock invoke embedding failed`. |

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

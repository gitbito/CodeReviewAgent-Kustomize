<!-- PROJECT SHIELDS -->

[![Visit bito.ai][bito-shield]][bito-url]
[![Issues][issues-shield]][issues-url]

<!-- PROJECT LOGO -->
<br />
<div align="center">

<h3 align="center">Bito AI Code Review Agent (Kustomize)</h3>

  <p align="center">
    Self-hosted Bito AI Code Review Agent for Kubernetes.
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
    <li><a href="#2-installation-requirements">Installation requirements</a></li>
    <li><a href="#3-installation-instructions">Installation instructions</a></li>
    <li><a href="#4-licensing">Licensing</a></li>
    <li><a href="#5-container-images">Container images</a></li>
    <li><a href="#6-troubleshooting-guide">Troubleshooting guide</a></li>
    <li><a href="#7-known-limitations">Known limitations</a></li>
    <li><a href="#8-support--contact">Support & contact</a></li>
  </ol>
</details>

<br />

<!-- Overview -->

## 1. Overview

Bito's **AI Code Review Agent** reviews your pull requests with full context of your codebase and posts its comments in your Git provider. This repository delivers it as a **Kustomize package** for your own Kubernetes cluster. Amazon EKS is the tested platform.

Every credential can come from AWS Secrets Manager, and Amazon Bedrock is reached through an IAM role, so no access key or password is written into the package or your Git repository.

---

### What you install

Everything runs in one namespace (`bito` in the examples).

| Workload | Kind | What it does |
|----------|------|--------------|
| `web-ui` | Deployment | The browser app. Its nginx forwards `/integration/`, `/auth/` and `/analytics/` to the services, so it's the only thing you expose |
| `integration-service` | Deployment | Git provider integration, webhooks, workspace settings. Starts one Kubernetes Job per pull request review |
| `cra` | Deployment | The review engine's control process |
| `llm-gateway` | Deployment | The only pod that calls the LLM provider. With Bedrock it holds the IAM role |
| `auth-service`, `analytics`, `adaptive-learning` | Deployments | Sign-in, review analytics, learned review rules |
| `embeddings-ollama` | Deployment | Text embeddings for review dedupe, acceptance scoring and adaptive learning |
| `platform-chart-mysql`, `-redis`, `-kafka`, `-qdrant` | StatefulSets | Bundled MySQL 8.4, Redis 7.2, Kafka 4.3 and Qdrant 1.15 |
| `cra-review-<id>` | Job, one per review | Runs the review, posts it, then exits |

* * *

<!-- Installation requirements -->

## 2. Installation requirements

Before you start, make sure your environment meets the following requirements. The [EKS deployment guide](docs/EKS_DEPLOYMENT_GUIDE.md#2-prerequisites) lists every item.

### **System requirements**

| Item | Requirement |
|------|-------------|
| Kubernetes | 1.28 or later |
| Nodes | x86-64 (amd64) or Graviton (arm64). Every image is published for both; the tested configuration is amd64 |
| Services | About 8 vCPU and 32 GiB free |
| Reviews | 2 to 4 vCPU and 4 to 8 GiB for each review running at the same time |
| Pod Security | The namespace must allow `baseline` (Kafka's init container runs as root) |

### **Tools on your workstation**

| Tool | Used for |
|------|----------|
| `kubectl` 1.27 or later | Builds the overlay (built-in Kustomize v5) and applies it |
| `bash` | `scripts/kustomize-apply.sh` and `scripts/gen-secrets.sh` |
| AWS CLI v2 | The IAM roles, the Pod Identity association, the secret |
| `sha256sum` or `shasum`, and `gpg` | Checking the package and its signature |
| `jq` and `curl` | The license status check and `scripts/admin-recovery.sh` |

### **Cluster add-ons and AWS resources**

| Needed for | What |
|------------|------|
| Bedrock access | EKS Pod Identity Agent add-on, or an IAM OIDC provider for IRSA |
| Secrets in AWS Secrets Manager | External Secrets Operator 0.16.0 or later |
| Storage | Amazon EFS CSI driver with an EFS file system, and the Amazon EBS CSI driver |
| Web access | An ingress controller (or a load balancer), a DNS name and a certificate |
| RBAC | The deployer may create Role and RoleBinding in the namespace |

### **Outbound network access**

| From | To |
|------|----|
| Nodes | Docker Hub (`docker.io/bitoai` and the other images in `VERSION`), unless you mirror them |
| `llm-gateway` | The Bedrock runtime endpoint of the Region |
| External Secrets Operator | STS and Secrets Manager in the Region |
| `integration-service` and the review Jobs | Your Git server |
| `embeddings-ollama` | `registry.ollama.ai`, once, for the model download (about 275 MB) |

* * *

<!-- Installation instructions -->

## 3. Installation instructions

### Step 1- Download and check the package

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

On a Mac without `sha256sum`, run `shasum -a 256 -c` on the same `.sha256` file. The signature check needs Bito's public signing key, which your Bito contact provides.

| Path | What it is |
|------|------------|
| `kustomize/base/` | The platform, generated from Bito's Helm chart. Never edit it |
| `kustomize/components/` | Optional: `aws-pod-identity`, `aws-iam-role`, `gateway-routing`, `external-secrets`, `self-hosted-embeddings`, `nfs-provisioner` |
| `kustomize/overlays/customer-example/` | The EKS overlay you copy and edit |
| `scripts/` | `kustomize-apply.sh`, `gen-secrets.sh`, `admin-recovery.sh` |
| `VERSION` | The package version and every image it runs |

### Step 2- Create the Bedrock role

Use EKS Pod Identity (`aws-pod-identity`) or IRSA (`aws-iam-role`), never both.

### Step 3- Create the secret

Every credential lives in one Secrets Manager secret, `bito-cra/platform`. Generate its JSON with `scripts/gen-secrets.sh`, or create the Kubernetes Secrets yourself.

### Step 4- Prepare storage, ingress, DNS and TLS

Create the EFS and EBS storage classes, then the DNS record and TLS certificate for your host.

### Step 5- Write your overlay

Copy `kustomize/overlays/customer-example/` to `kustomize/overlays/<SITE>/` and fill in your host, Region, role, license and first-administrator settings in its `config.env`.

### Step 6- Apply

```bash
scripts/kustomize-apply.sh kustomize/overlays/<SITE>
```

### Step 7- Verify

```bash
kubectl -n bito get externalsecret
kubectl -n bito get pods
curl -sS https://<HOST>/auth/api/license/status | jq '{state, usable, reason, source, workspace_id, admin_email}'
```

### Step 8- License the installation and connect your Git provider

Open `https://<HOST>`, license the installation ([Licensing](#4-licensing)), sign in as the first administrator, and connect your Git provider.

For every step in full, see the [EKS deployment guide](docs/EKS_DEPLOYMENT_GUIDE.md).

* * *

<!-- Licensing -->

## 4. Licensing

An installation gets its license in one of two ways:

| Option | How it works |
|--------|--------------|
| **Activated in the UI** (default) | The license screen shows an activation code. Send it to your Bito contact and paste the key they return |
| **From your Bito license server** | The installation fetches its license at start. Install the **[Bito License Server](https://github.com/gitbito/bito-license-kustomize)** first |

License server settings, in the overlay's `config.env`:

| Setting | Value |
|---------|-------|
| `licenseWorkspaceId` | Your Bito workspace number. It must match the license server's, and AI Architect's if you run it |
| `licenseServerUrl` | Your license server's base URL, for example `https://license.<YOUR_DOMAIN>`. Empty means activated in the UI |
| `licenseServerCaFile` | `/etc/bito/license-server-ca/ca.crt`, with the `license-server-ca` ConfigMap, when the server uses a private CA |
| `licenseServerAllowHttp` | `true` (default) accepts an `http://` URL; `false` accepts only `https://` |

The license server's access key goes in the Secrets Manager secret as `license-server-access-key`. Each installation uses one slot of the license's install limit.

```bash
curl -sS https://<HOST>/auth/api/license/status | jq .usable    # prints true once licensed
```

* * *

<!-- Container images -->

## 5. Container images

The images come from Docker Hub: Bito's from `docker.io/bitoai`, plus MySQL, Redis, Apache Kafka, Qdrant, busybox and Ollama. The package's `VERSION` file lists every image with its tag. To run them from your own registry, copy them with their tags and add an `images:` override to your overlay (section 8 of the [EKS deployment guide](docs/EKS_DEPLOYMENT_GUIDE.md)).

* * *

<!-- Troubleshooting guide -->

## 6. Troubleshooting guide

```bash
# Pods and secrets
kubectl -n bito get pods
kubectl -n bito get externalsecret

# License state
curl -sS https://<HOST>/auth/api/license/status | jq .

# LLM gateway and Bedrock
kubectl -n bito logs deploy/llm-gateway | grep -E 'bedrock credentials mode|provider registered'

# Review Jobs
kubectl -n bito get jobs -w
```

Section 15 of the [EKS deployment guide](docs/EKS_DEPLOYMENT_GUIDE.md) has the full troubleshooting table.

* * *

<!-- Known limitations -->

## 7. Known limitations

| Item | Detail |
|------|--------|
| CPU architecture | Tested on amd64 nodes only. The images are published for arm64 (Graviton) too, but arm64 nodes have not been tested |
| Pod Security | The pods meet `baseline`, not `restricted` |
| Embeddings model | `embeddings-ollama` downloads its model from `registry.ollama.ai` on first start |

* * *

<!-- Support & contact -->

## 8. Support & contact

For comprehensive information and guidance on the Code Review Agent, please refer to our **[documentation](https://docs.bito.ai/)**. Should you require further assistance or have any inquiries, our support team is readily available to assist you.

Feel free to reach out to us via email at: **[support@bito.ai](mailto:support@bito.ai)**

<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->

[bito-shield]: https://img.shields.io/badge/Visit%20bito.ai-black.svg?style=for-the-badge&colorB=%232baaff
[bito-url]: https://bito.ai/
[issues-shield]: https://img.shields.io/github/issues/gitbito/CodeReviewAgent-Kustomize.svg?style=for-the-badge
[issues-url]: https://github.com/gitbito/CodeReviewAgent-Kustomize/issues

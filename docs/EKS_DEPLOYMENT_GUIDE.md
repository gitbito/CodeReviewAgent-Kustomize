# Deploying Bito Code Review Agent on Amazon EKS

Install Bito Code Review Agent on Amazon EKS from the Kustomize package, step by step.

## Contents

- [Overview](#overview)
- [Before you begin](#before-you-begin)
- [Step 1: Download the package](#step-1-download-the-package)
- [Step 2: Create the overlay](#step-2-create-the-overlay)
- [Step 3: Provide secrets](#step-3-provide-secrets)
- [Step 4: Configure storage](#step-4-configure-storage)
- [Step 5: Configure ingress](#step-5-configure-ingress)
- [Step 6: Grant Bedrock access](#step-6-grant-bedrock-access)
  - [Embeddings](#embeddings)
- [Step 7: Configuration settings](#step-7-configuration-settings)
  - [License](#license)
  - [First administrator](#first-administrator)
  - [Email service](#email-service)
  - [Models](#models)
  - [Node placement](#node-placement)
  - [Resources](#resources)
- [Step 8: Validate the overlay](#step-8-validate-the-overlay)
- [Step 9: Deploy](#step-9-deploy)
- [Step 10: Verify the deployment](#step-10-verify-the-deployment)
- [Step 11: Configure the platform](#step-11-configure-the-platform)
- [Container images](#container-images)
- [Settings reference](#settings-reference)
- [Validated configuration](#validated-configuration)
- [Day-2 operations](#day-2-operations)
- [Troubleshooting](#troubleshooting)
- [Known limitations](#known-limitations)

## Overview

Install Bito Code Review Agent on your Amazon EKS cluster from the Kustomize package. You keep your settings in an overlay in your own Git repository, store credentials in AWS Secrets Manager, and give Bito access to Amazon Bedrock through an IAM role. No access key or password is ever written to your repository.

### What you deploy

Everything runs in one namespace, `bito`. The IAM trust policies (Steps 3 and 6), the Pod Identity association and the commands in this guide name it. To use another namespace, change it in your overlay's `kustomization.yaml` and in each of those places.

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

### How the deployment works

- **The package** holds the platform (`kustomize/base/`) and optional pieces you switch on (`kustomize/components/`). You never edit them, so an upgrade replaces them as a whole.
- **Your overlay** is a copy of the example overlay, already set up for EKS. It holds your host, Region, roles and settings.
- **The deploy script**, `scripts/kustomize-apply.sh`, checks the overlay and then applies it in order:

```text
check → namespace → secrets ready → apply → wait for every service
```

The script stops before it changes anything if a placeholder is left or a secret the services need is missing.

### Installation at a glance

1. [Check the prerequisites](#before-you-begin): tools, cluster add-ons, AWS resources.
2. [Download the package](#step-1-download-the-package).
3. [Create your overlay](#step-2-create-the-overlay) from the example.
4. [Provide secrets](#step-3-provide-secrets) in AWS Secrets Manager.
5. [Configure storage](#step-4-configure-storage) on Amazon EFS and EBS.
6. [Configure ingress](#step-5-configure-ingress), DNS and TLS.
7. [Grant Bedrock access](#step-6-grant-bedrock-access) through an IAM role, and choose where the [embeddings](#embeddings) run.
8. [Change configuration settings](#step-7-configuration-settings): license, first administrator, email service, models.
9. [Validate the overlay](#step-8-validate-the-overlay).
10. [Deploy](#step-9-deploy).
11. [Verify the deployment](#step-10-verify-the-deployment).
12. [Configure the platform](#step-11-configure-the-platform): license it, sign in as the administrator, connect your Git provider.

### Choose your options

Decide these before you start. The example overlay is already set up for the default of each.

| Decision | Options | Default | Step |
|---|---|---|---|
| Bedrock identity | EKS Pod Identity or IRSA | EKS Pod Identity | [Grant Bedrock access](#step-6-grant-bedrock-access) |
| Embeddings | Amazon Bedrock (Titan Text Embeddings V2), or a model in the cluster | Amazon Bedrock | [Embeddings](#embeddings) |
| Secrets | AWS Secrets Manager, or Kubernetes Secrets you create yourself | Secrets Manager | [Provide secrets](#step-3-provide-secrets) |
| Ingress | Your ingress controller or your own route | Your ingress controller | [Configure ingress](#step-5-configure-ingress) |
| License | Fetched from your Bito license server, or activated in the web app with a key from Bito | Activated in the web app | [License](#license) |
| First administrator | A named address, or the first person to sign in with an emailed code | A named address | [First administrator](#first-administrator) |
| Email service | None, your SMTP relay, or SendGrid | None | [Email service](#email-service) |
| Images | Docker Hub, or your own registry | Docker Hub | [Container images](#container-images) |

> [!TIP]
> A typical set-up: secrets in AWS Secrets Manager, EKS Pod Identity for Bedrock, an AWS Application Load Balancer with an ACM certificate, and a named first administrator. That is the example overlay with only your host, Region and roles filled in.

<details>
<summary>Components that must not be combined</summary>

- `aws-pod-identity` and `aws-iam-role`: list one only.
- `external-secrets` needs one of those two. Without it, the deploy script stops and says so.
- Keep `gateway-routing` listed with either: it makes llm-gateway the only pod that calls Bedrock.
- `bedrock-embeddings` and `self-hosted-embeddings`: list one only. The deploy script stops if you list both.

</details>

<details>
<summary>Placeholders used in this guide</summary>

Replace every placeholder, angle brackets included.

| Placeholder | Meaning |
|---|---|
| `<VERSION>` | The package version Bito gave you |
| `<SITE>` | A name for your overlay, for example `prod` |
| `<HOST>` | The host name your users open, for example `bito.example.internal` |
| `<REGION>` | The AWS Region of the cluster, the secret and Bedrock |
| `<ACCOUNT_ID>` | Your AWS account ID |
| `<CLUSTER>` | The EKS cluster name |
| `<OIDC_PROVIDER>` | The cluster's OIDC issuer without `https://` |
| `<BEDROCK_ROLE>` | The IAM role llm-gateway uses for Bedrock |
| `<SECRETS_READER_ROLE>` | The IAM role the External Secrets Operator uses |
| `<EFS_ID>` | Your EFS file system ID |
| `<WORKSPACE_ID>` | The Bito workspace ID your license is for |
| `<ADMIN_EMAIL>` | The first administrator's email address |

</details>

## Before you begin

Put these in place before the first deploy. Each row says what happens if it is missing.

### Tools on your workstation

| Tool | Used for |
|---|---|
| `kubectl` 1.31 or later | Building and applying the overlay |
| bash | The package's scripts (bash 3.2, the macOS default, works) |
| AWS CLI v2 | The IAM roles, the Pod Identity association and the secret |
| `curl`, `tar` | Downloading and unpacking the package |
| `jq` | Reading the license status, and the admin recovery script |

### Cluster add-ons and AWS resources

| Needed when you use | Install or create | If it is missing |
|---|---|---|
| Every install | An Amazon EKS cluster with about 8 vCPU and 32 GiB free for the services, plus 2 to 4 vCPU and 4 to 8 GiB for each review running at the same time | Pods stay Pending. |
| Every install | A Git provider: GitHub.com or GitHub Enterprise Server, GitLab.com or GitLab self-managed, Bitbucket Cloud or Bitbucket Data Center | Bito has no pull requests to review. |
| Every install | Permission to create Roles and RoleBindings in the namespace. Bito starts its review Jobs through a Role. | The deploy fails on the Role. |
| Secrets Manager | External Secrets Operator 0.16.0 or later, watching the namespace | The deploy script stops before applying anything. |
| EKS Pod Identity | The EKS Pod Identity Agent add-on | Bedrock calls fail. |
| IRSA (for Bedrock, or for the External Secrets Operator) | An IAM OIDC provider for the cluster. Without one, use EKS Pod Identity for Bedrock and **No IAM OIDC provider** in Step 3. | The roles can't be assumed. |
| Every install | The Amazon EFS CSI driver, an EFS file system with a mount target in every Availability Zone your nodes use, and NFS (TCP 2049) allowed from the nodes | Shared volumes stay Pending or fail to mount. |
| Every install | The Amazon EBS CSI driver | The database volumes stay Pending. |
| Every install | An ingress controller or your own route, a DNS name and a certificate | Nothing answers on your host. |

### Network access

If you restrict outbound traffic, allow:

| From | To |
|---|---|
| Nodes | Docker Hub, unless you copy the images to your own registry ([Container images](#container-images)) |
| llm-gateway | The Bedrock runtime endpoint of your Region (models, and embeddings by default), and the EKS Pod Identity Agent (`169.254.170.23`, port 80) or AWS STS (IRSA) |
| External Secrets Operator | AWS STS and Secrets Manager in your Region |
| integration-service and the review Jobs | Your Git server |

With embeddings on Bedrock (the default), the texts to embed leave the cluster for the same Bedrock runtime endpoint.

With embeddings in the cluster, `embeddings-ollama` needs no outbound access: its image has the embeddings model inside. The package then ships one NetworkPolicy: only llm-gateway may call `embeddings-ollama`.

### Pod Security

The namespace must allow the `baseline` Pod Security level. The Kafka pod needs a root init container, which `restricted` refuses.

### Node architecture

Use amd64 (x86-64) or arm64 (Graviton) nodes. Every image is published for both. Bito has validated this release on amd64 ([Validated configuration](#validated-configuration)).

## Step 1: Download the package

Bito publishes each release on GitHub, in [gitbito/CodeReviewAgent-Kustomize](https://github.com/gitbito/CodeReviewAgent-Kustomize/releases). Every release carries the package as a release asset. Your Bito contact gives you the version.

### Download

```bash
VERSION=<VERSION>
BASE=https://github.com/gitbito/CodeReviewAgent-Kustomize/releases/download/$VERSION
curl -fLO $BASE/bito-code-review-agent-kustomize-$VERSION.tar.gz
```

You can also download it from the release page in a browser. If the machine you install from can't reach GitHub, download it on one that can and copy it over.

### Unpack into your Git repository

```bash
tar -xzf bito-code-review-agent-kustomize-$VERSION.tar.gz
cd bito-code-review-agent-kustomize-$VERSION
```

Run every later command from this folder.

<details>
<summary>What is in the package</summary>

| Path | Contents |
|---|---|
| `kustomize/base/` | The platform. Don't edit it: each release replaces it. |
| `kustomize/components/` | Optional pieces: `aws-pod-identity`, `aws-iam-role`, `gateway-routing`, `external-secrets`, `bedrock-embeddings`, `self-hosted-embeddings`, `nfs-provisioner` |
| `kustomize/overlays/customer-example/` | The example overlay for EKS, which you copy ([Step 2](#step-2-create-the-overlay)) |
| `scripts/kustomize-apply.sh` | Checks and deploys your overlay ([Step 9](#step-9-deploy)) |
| `scripts/gen-secrets.sh` | Generates the secret values ([Step 3](#step-3-provide-secrets)) |
| `scripts/admin-recovery.sh` | Restores administrator access ([Day-2 operations](#day-2-operations)) |
| `VERSION` | The package version and every image it runs |
| `CHANGES.md` | What changed since the previous release |

</details>

## Step 2: Create the overlay

Your overlay is where all your settings live. Start from the example overlay: it's already set up for EKS, with Pod Identity for Bedrock, secrets from AWS Secrets Manager, EFS and gp3 storage, and embeddings from Amazon Bedrock.

### Copy the example overlay

```bash
cp -r kustomize/overlays/customer-example kustomize/overlays/<SITE>
```

Edit only your copy, and commit it to your Git repository. With Secrets Manager the overlay holds no secret. If you create the Secrets yourself ([Step 3](#step-3-provide-secrets)), first add `kustomize/overlays/<SITE>/secrets/` to your `.gitignore`: `gen-secrets.sh` writes passwords there.

### Set your host and Region

In `config.env`, set your host in four URLs and your Region:

`kustomize/overlays/<SITE>/config.env`:

```bash
webUiHost=<HOST>
webUiExternalUrl=https://<HOST>
appBaseUrl=https://<HOST>
integrationBaseUrl=https://<HOST>/integration/int/api/v1/webhook
awsRegion=<REGION>
awsBedrockRegion=<REGION>
```

- `webUiExternalUrl` is the address users open, and the base of the links Bito puts in pull request comments. No trailing slash.
- `appBaseUrl` is the address in invitation emails. It's usually the same.
- `integrationBaseUrl` is where your Git provider sends webhooks. It must be reachable from your Git server.
- `awsRegion` is also where the deploy reads the Secrets Manager secret.

Then put the same host in `onprem-config.json`, which the web app reads:

`kustomize/overlays/<SITE>/onprem-config.json`:

```json
{
  "agentUrl": "https://<HOST>/integration/",
  "agentInstanceUrl": "https://<HOST>/integration/",
  "agentIntUrl": "https://<HOST>/integration/",
  "qmmService": "https://<HOST>/analytics/",
  "authService": "https://<HOST>/auth/"
}
```

> [!NOTE]
> In `config.env`, keep every comment on a line of its own. A `#` after a value becomes part of the value.

### List your components

The example overlay lists these. Keep them unless a later step tells you to swap one.

`kustomize/overlays/<SITE>/kustomization.yaml`:

```yaml
components:
  - ../../components/aws-pod-identity
  - ../../components/gateway-routing
  - ../../components/external-secrets
  - ../../components/bedrock-embeddings
```

> [!IMPORTANT]
> Don't set `namePrefix` or `nameSuffix` in the overlay. The services find each other by their fixed names.

### Where your changes go

| File | What you set | Step |
|---|---|---|
| `config.env` | Host, Region, license, first administrator, email service, models | This step, [Step 7](#step-7-configuration-settings) |
| `onprem-config.json` | Your host, for the web app | This step |
| `kustomization.yaml` | The role the External Secrets Operator uses; the Bedrock component; the embeddings component | [Step 3](#step-3-provide-secrets), [Step 6](#step-6-grant-bedrock-access), [Embeddings](#embeddings) |
| `patches/storage-rwx.yaml` | Only if your EFS storage class has another name, or for other sizes | [Step 4](#step-4-configure-storage) |
| `patches/ingress.yaml` | Your IngressClass, annotations and TLS | [Step 5](#step-5-configure-ingress) |
| `patches/node-placement.yaml`, `patches/integration-service.yaml` | Optional: dedicated node groups and review size | [Node placement](#node-placement), [Resources](#resources) |

## Step 3: Provide secrets

Bito keeps every credential in one AWS Secrets Manager secret, `bito-cra/platform`. The External Secrets Operator copies it into the cluster, so nothing secret is in your overlay. Pick the setup that matches your environment.

### Choose your setup

| Your environment | Setup |
|---|---|
| The cluster has an IAM OIDC provider. The operator reads the secret with an IAM role of its own. | **Secrets Manager** |
| The cluster has no IAM OIDC provider (for example EKS Pod Identity only). The operator reads the secret with its own credentials. | **No IAM OIDC provider** |
| You already run a ClusterSecretStore for AWS Secrets Manager. | **Your ClusterSecretStore** |
| You manage Kubernetes Secrets yourself, with `kubectl`, Sealed Secrets or SOPS. | **Create the Secrets yourself** |

### Create the secret

For every setup except **Create the Secrets yourself**:

1. Generate the secret's values. The script writes them to a file only you can read, and prints none of them:

   ```bash
   scripts/gen-secrets.sh --aws-secret bito-cra-platform.json
   ```

2. Fill in the values only you have, and leave the others as they are:

   - `license-server-access-key`: only if your license comes from a Bito license server ([License](#license))
   - `smtp-username`, `smtp-password`, `smtp-ca-pem`: only for an SMTP relay that needs a login or uses a private CA ([Email service](#email-service)). Write the PEM with `\n` line breaks.
   - `sendgrid-api-key`: only with SendGrid

3. Create the secret, then delete the file:

   ```bash
   aws secretsmanager create-secret --region <REGION> --name bito-cra/platform \
     --secret-string file://bito-cra-platform.json
   shred -u bito-cra-platform.json 2>/dev/null || rm -P bito-cra-platform.json
   ```

   The last line deletes the file on Linux (`shred`) and on macOS (`rm -P`).

<details>
<summary>Create it in the AWS console instead</summary>

Choose **Other type of secret**, open the **Plaintext** tab and paste the whole file. Don't use the Key/value tab: it doesn't keep empty values reliably. Keep the default `aws/secretsmanager` encryption key, or allow `kms:Decrypt` on your own key in the operator's role.

</details>

<details>
<summary>Moving an existing installation to Secrets Manager</summary>

If Bito already runs with Secrets you created by hand, copy their current values instead of generating new ones. New values would lock the services out of the database and make stored Git tokens unreadable.

```bash
scripts/gen-secrets.sh --aws-secret bito-cra-platform.json --from-cluster bito
```

</details>

### Add it to your overlay

#### Secrets Manager

The `external-secrets` component is already in the overlay.

**You need:** the ARN of the role the operator uses.

##### Add to your overlay

Replace the placeholder role in the patch that's already in the file:

`kustomize/overlays/<SITE>/kustomization.yaml`:

```yaml
patches:
  - target:
      kind: ServiceAccount
      name: bito-external-secrets
    patch: |-
      - op: replace
        path: /metadata/annotations/eks.amazonaws.com~1role-arn
        value: arn:aws:iam::<ACCOUNT_ID>:role/<SECRETS_READER_ROLE>
```

<details>
<summary>Create the IAM role</summary>

1. Find the cluster's OIDC issuer:

   ```bash
   aws eks describe-cluster --name <CLUSTER> --region <REGION> --query cluster.identity.oidc.issuer --output text
   ```

2. Create the role with this trust policy:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Effect": "Allow",
       "Principal": { "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/<OIDC_PROVIDER>" },
       "Action": "sts:AssumeRoleWithWebIdentity",
       "Condition": { "StringEquals": {
         "<OIDC_PROVIDER>:sub": "system:serviceaccount:bito:bito-external-secrets",
         "<OIDC_PROVIDER>:aud": "sts.amazonaws.com"
       } }
     }]
   }
   ```

3. Attach this permission policy:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Effect": "Allow",
       "Action": "secretsmanager:GetSecretValue",
       "Resource": "arn:aws:secretsmanager:<REGION>:<ACCOUNT_ID>:secret:bito-cra/platform-*"
     }]
   }
   ```

</details>

**OR**

#### No IAM OIDC provider

The operator signs in with its own pod's credentials, so the overlay needs no role for it.

**You need:** read access to the secret for the operator's own role: `secretsmanager:GetSecretValue` on `bito-cra/platform`, as in the permission policy of the **Secrets Manager** section.

##### Add to your overlay

Remove the role patch from the **Secrets Manager** section, and add:

`kustomize/overlays/<SITE>/kustomization.yaml`:

```yaml
patches:
  - target: {group: external-secrets.io, kind: SecretStore, name: bito-secrets-store}
    patch: |-
      - op: remove
        path: /spec/provider/aws/auth
```

> [!NOTE]
> The operator's own credentials then serve every SecretStore in the cluster that has no sign-in of its own.

**OR**

#### Your ClusterSecretStore

Point Bito's six ExternalSecrets at your store, and remove the store and ServiceAccount the package brings.

##### Add to your overlay

Remove the role patch from the **Secrets Manager** section, and add:

`kustomize/overlays/<SITE>/kustomization.yaml`:

```yaml
patches:
  - target: {group: external-secrets.io, kind: ExternalSecret}
    patch: |-
      - op: replace
        path: /spec/secretStoreRef
        value: {kind: ClusterSecretStore, name: <your-store>}
  - target: {group: external-secrets.io, kind: SecretStore, name: bito-secrets-store}
    patch: |-
      $patch: delete
      apiVersion: external-secrets.io/v1
      kind: SecretStore
      metadata: {name: bito-secrets-store}
  - target: {kind: ServiceAccount, name: bito-external-secrets}
    patch: |-
      $patch: delete
      apiVersion: v1
      kind: ServiceAccount
      metadata: {name: bito-external-secrets}
```

**OR**

#### Create the Secrets yourself

You create the Kubernetes Secrets the services read. Only their names and keys matter, so any tool works.

##### Add to your overlay

In `kustomization.yaml`, remove `- ../../components/external-secrets` and the role patch, and add:

`kustomize/overlays/<SITE>/kustomization.yaml`:

```yaml
secretGenerator:
  - name: platform-chart-mysql-users
    envs:
      - secrets/mysql-users.env
  - name: auth-admin-bootstrap
    envs:
      - secrets/admin-bootstrap.env
    options:
      disableNameSuffixHash: true
```

##### Create the Secrets

```bash
kubectl create namespace bito

kubectl create secret generic platform-secrets -n bito \
  --from-literal=encryption-key="$(openssl rand -base64 32)" \
  --from-literal=webhook-secret="$(openssl rand -hex 24)" \
  --from-literal=bitoai-embedding-key="" \
  --from-literal=auth-token="" \
  --from-literal=internal-service-token="$(openssl rand -hex 24)" \
  --from-literal=access-key-cache-signing-key="$(openssl rand -hex 32)"

kubectl create secret generic llm-credentials -n bito \
  --from-literal=anthropic-api-key="" \
  --from-literal=openai-api-key="" \
  --from-literal=xai-api-key="" \
  --from-literal=aws-access-key-id="" \
  --from-literal=aws-secret-access-key=""

scripts/gen-secrets.sh kustomize/overlays/<SITE>
```

The last command writes the database passwords and the first administrator's starting password into `secrets/` in your overlay. Back these files up, and never generate them again for a running installation. Keep them out of Git: add `kustomize/overlays/<SITE>/secrets/` to your `.gitignore`.

The next two Secrets are optional: the deploy and the services work without them. Create one only for the feature that uses it.

```bash
kubectl create secret generic license-server-access -n bito \
  --from-literal=access-key="<ACCESS_KEY>"

kubectl create secret generic auth-credentials -n bito \
  --from-literal=smtp-username="<USER>" \
  --from-literal=smtp-password="<PASSWORD>" \
  --from-file=smtp-ca.pem=<RELAY_CA_PEM_FILE> \
  --from-literal=sendgrid-api-key="<SENDGRID_API_KEY>"
```

- `license-server-access`: only when your license comes from a license server.
- `auth-credentials`: only for an email service. Keep the keys you use and leave out the others: `smtp-username` and `smtp-password` for a relay that needs a login, `smtp-ca.pem` for a relay with a private CA, `sendgrid-api-key` for SendGrid.

The CA key is named `smtp-ca.pem` in the Kubernetes Secret, and `smtp-ca-pem` as a property in Secrets Manager.

> [!WARNING]
> Never change `encryption-key`, `webhook-secret` or `mysql-root-password` after the first install. Bito encrypts stored Git tokens with the first, Git providers sign webhooks with the second (GitHub too, except a GitHub Enterprise App created from Bito's setup page), and the database depends on the third.

### Reference

The values in `bito-cra/platform`, and the Kubernetes Secret each one is copied to:

| Property | Kubernetes Secret | Value |
|---|---|---|
| `encryption-key` | `platform-secrets` | Generated. Never change it. |
| `webhook-secret` | `platform-secrets` | Generated. Git providers sign webhooks with it, GitHub included; a GitHub Enterprise App created from Bito's setup page keeps its own secret. Must not be empty. Never change it. |
| `bitoai-embedding-key`, `auth-token` | `platform-secrets` | Empty, unless Bito gives you a value |
| `internal-service-token` | `platform-secrets` | Generated. Required. integration-service sends it to auth-service to fetch a user's Bito key. |
| `access-key-cache-signing-key` | `platform-secrets` | Generated. Required, at least 32 characters. auth-service signs the API access keys it caches with it, and user sessions with a key derived from it; analytics and integration-service check them. Changing it signs every user out once. |
| `anthropic-api-key`, `openai-api-key`, `xai-api-key` | `llm-credentials` | Empty: Bedrock is reached through the IAM role |
| `mysql-root-password` | `platform-chart-mysql-users` | Generated. Never change it. |
| `replication-password`, `auth-service-password`, `adaptive-learning-password`, `quality-mgr-password`, `integration-password` | `platform-chart-mysql-users` | Generated |
| `admin-bootstrap-password` | `auth-admin-bootstrap` | Generated: the first administrator's starting password |
| `license-server-access-key` | `license-server-access` | With a license server: the access key it gives you. Empty otherwise. |
| `smtp-username`, `smtp-password`, `smtp-ca-pem` | `auth-credentials` | For an SMTP relay that needs them. Empty otherwise. |
| `sendgrid-api-key` | `auth-credentials` | With SendGrid: the key from Bito. Empty otherwise. |

> [!IMPORTANT]
> Keep every property in the secret, even the empty ones. If one is missing, the matching Kubernetes Secret isn't created and the deploy stops.

## Step 4: Configure storage

Bito stores review data on Amazon EFS, which several pods share, and its databases on Amazon EBS. Create one storage class for each. The overlay expects them to be named `efs-sc` and `gp3`.

### What needs storage

| Volumes | Storage class |
|---|---|
| Seven shared volumes for review logs, cloned repositories, custom rules and review results. Several pods use them at once. | EFS, `efs-sc` |
| Five database volumes for MySQL, Redis, Kafka and Qdrant | EBS, `gp3` |

### Shared volumes on EFS

<details>
<summary>Create the EFS storage class</summary>

`storageclass-efs-sc.yaml`:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: efs-sc
provisioner: efs.csi.aws.com
parameters:
  provisioningMode: efs-ap
  fileSystemId: <EFS_ID>
  directoryPerms: "700"
```

```bash
kubectl apply -f storageclass-efs-sc.yaml
```

</details>

Already have an EFS storage class with another name? Set that name in `patches/storage-rwx.yaml`.

### Database volumes on EBS

<details>
<summary>Create the gp3 storage class</summary>

`storageclass-gp3.yaml`:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: "true"
  fsType: ext4
volumeBindingMode: WaitForFirstConsumer
```

```bash
kubectl apply -f storageclass-gp3.yaml
```

</details>

Already have a gp3 class with another name? Set it in the two gp3 patches in `kustomization.yaml`.

> [!IMPORTANT]
> An EBS volume stays in the Availability Zone where it was created. If you place Bito on its own node group ([Node placement](#node-placement)), give that group nodes in those zones, or the databases can't start after a pod moves.

### Optional changes

- **Keep volumes when you uninstall.** Neither class sets `reclaimPolicy`, so deleting a claim deletes its data. Add `reclaimPolicy: Retain` to both classes to keep it.
- **Volume sizes.** The shared volumes are 3 to 10 GiB each and can grow later if the class allows expansion. See [Resources](#resources).

> [!NOTE]
> Set the class names before the first deploy. A volume's storage class can't change after it's created.

## Step 5: Configure ingress

Users reach Bito on one host, `https://<HOST>`. Route it to the `web-ui` Service on port 80; the web app forwards everything else inside the cluster. No other service needs to be exposed.

### Choose your setup

| Your environment | Setup |
|---|---|
| You run an ingress controller: the AWS Load Balancer Controller, ingress-nginx or another. | **Ingress controller** |
| You route with something else: Gateway API, a service mesh, or a load balancer you manage. | **Your own route** |

With neither, install the [AWS Load Balancer Controller](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html) and use **Ingress controller**. The example overlay is already set up for its ALB.

### Add it to your overlay

#### Ingress controller

The overlay includes one Ingress, `web-ui-ingress`. It takes its host from `webUiHost` in `config.env`.

**You need:** your IngressClass and, for TLS in the cluster, a TLS Secret.

##### Add to your overlay

In `patches/ingress.yaml`, set `ingressClassName` and uncomment the annotations for your controller:

`kustomize/overlays/<SITE>/patches/ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ui-ingress
  # annotations:
  #   # AWS Load Balancer Controller (ingressClassName: alb):
  #   alb.ingress.kubernetes.io/scheme: internal
  #   alb.ingress.kubernetes.io/target-type: ip
  #   alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS": 443}]'
  #   alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:<region>:<account>:certificate/<id>
  #   alb.ingress.kubernetes.io/healthcheck-path: /
  #   alb.ingress.kubernetes.io/load-balancer-attributes: idle_timeout.timeout_seconds=180
  #   # ingress-nginx (ingressClassName: nginx):
  #   nginx.ingress.kubernetes.io/proxy-body-size: 50m
  #   nginx.ingress.kubernetes.io/proxy-read-timeout: "180"
spec:
  ingressClassName: CHANGE_ME
  tls:
    - hosts:
        - CHANGE_ME.example.com
      secretName: bito-tls
```

<details>
<summary>TLS in the cluster: create the TLS Secret</summary>

```bash
kubectl create secret tls bito-tls -n bito --cert=tls.crt --key=tls.key
```

</details>

<details>
<summary>TLS ends at a load balancer (for example an ALB with an ACM certificate)</summary>

Delete the `tls:` block in `patches/ingress.yaml`, and the `spec.tls.0.hosts.0` line under `replacements:` in `kustomization.yaml`.

</details>

**OR**

#### Your own route

Remove the package's Ingress and point your route at `web-ui`, port 80.

##### Add to your overlay

Remove the `patches/ingress.yaml` entry and the Ingress lines under `replacements:`, and add:

`kustomize/overlays/<SITE>/kustomization.yaml`:

```yaml
patches:
  - patch: |-
      $patch: delete
      apiVersion: networking.k8s.io/v1
      kind: Ingress
      metadata:
        name: web-ui-ingress
```

### Requirements

Whichever setup you use, make sure of these:

| Requirement | Detail |
|---|---|
| DNS | `<HOST>` points at your ingress or load balancer. You create the record. |
| HTTPS | TLS ends at your ingress or load balancer, with your certificate. |
| Timeout | At least 180 seconds. On an ALB: `idle_timeout.timeout_seconds=180`. |
| Request size | Several MB, for large webhooks from your Git provider. ingress-nginx allows 1 MB by default: raise it with `nginx.ingress.kubernetes.io/proxy-body-size`. |
| Webhooks | Your Git server reaches `https://<HOST>/integration/int/api/v1/webhook`. GitHub.com, GitLab.com and Bitbucket Cloud reach it from the internet. GitHub Enterprise Server, GitLab self-managed and Bitbucket Data Center reach it from your network. |

<details>
<summary>Accept webhooks from the internet, keep the web app internal</summary>

With GitHub.com, GitLab.com or Bitbucket Cloud, you can expose only the webhook path on a public host. Add this file to `resources:` in `kustomization.yaml`:

`kustomize/overlays/<SITE>/webhook-ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: bito-webhook
spec:
  ingressClassName: <public-ingress-class>
  tls:
    - hosts: [<public-host>]
      secretName: bito-webhook-tls
  rules:
    - host: <public-host>
      http:
        paths:
          - path: /int/api/v1/webhook
            pathType: Prefix
            backend:
              service:
                name: integration-service
                port:
                  number: 8080
```

Then set the public address in `config.env`:

`kustomize/overlays/<SITE>/config.env`:

```bash
integrationBaseUrl=https://<public-host>/int/api/v1/webhook
```

</details>

## Step 6: Grant Bedrock access

Bito calls Amazon Bedrock from one pod, llm-gateway, with an IAM role. No other pod gets AWS access, and no access key is stored anywhere.

### Choose your setup

| Your environment | Setup |
|---|---|
| The EKS Pod Identity Agent add-on is installed. This is the example overlay's set-up. | **EKS Pod Identity** |
| The cluster has an IAM OIDC provider and you use IRSA. | **IRSA** |

### Add it to your overlay

#### EKS Pod Identity

Keep `../../components/aws-pod-identity` in `components:`. The overlay names no role: EKS links it to the pod.

<details>
<summary>Create the IAM role and the association</summary>

1. Create the role with this trust policy, and attach the [permission policy](#bedrock-permission-policy):

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Effect": "Allow",
       "Principal": { "Service": "pods.eks.amazonaws.com" },
       "Action": ["sts:AssumeRole", "sts:TagSession"]
     }]
   }
   ```

2. Link the role to llm-gateway, before the first deploy:

   ```bash
   aws eks create-pod-identity-association --region <REGION> --cluster-name <CLUSTER> \
     --namespace bito --service-account llm-gateway \
     --role-arn arn:aws:iam::<ACCOUNT_ID>:role/<BEDROCK_ROLE>
   ```

</details>

> [!IMPORTANT]
> A pod gets the role only if it starts after the association exists. If you create the association after deploying, restart llm-gateway:
>
> ```bash
> kubectl -n bito rollout restart deployment/llm-gateway
> ```

**OR**

#### IRSA

**You need:** the role's ARN.

##### Add to your overlay

In `kustomization.yaml`, replace `../../components/aws-pod-identity` with `../../components/aws-iam-role`. Then set the role in `config.env`:

`kustomize/overlays/<SITE>/config.env`:

```bash
awsRoleArn=arn:aws:iam::<ACCOUNT_ID>:role/<BEDROCK_ROLE>
```

<details>
<summary>Create the IAM role</summary>

Create the role with this trust policy, and attach the [permission policy](#bedrock-permission-policy):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/<OIDC_PROVIDER>" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": { "StringEquals": {
      "<OIDC_PROVIDER>:sub": "system:serviceaccount:bito:llm-gateway",
      "<OIDC_PROVIDER>:aud": "sts.amazonaws.com"
    } }
  }]
}
```

</details>

### Bedrock permission policy

The permission policy, the same for both setups:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
    "Resource": [
      "arn:aws:bedrock:*::foundation-model/*",
      "arn:aws:bedrock:<REGION>:<ACCOUNT_ID>:inference-profile/*"
    ]
  }]
}
```

Reviews use the global cross-Region inference profiles in [Models](#models), so the foundation-model resource allows every Region. Bito doesn't use Region-specific profiles such as `us.` or `eu.`. The same resource also allows the embeddings model, `amazon.titan-embed-text-v2:0` ([Embeddings](#embeddings)).

To allow only the models Bito uses, attach this policy instead. A global profile needs three resources for each model: the profile in your Region, the model in your Region, and the model with no Region, which covers every Region Bedrock routes the request to. The embeddings model is called in your Region only, so it needs one resource. If you change a model in [Models](#models), change it here too. If you run the embeddings in the cluster, you can leave out the embeddings model.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
    "Resource": [
      "arn:aws:bedrock:<REGION>:<ACCOUNT_ID>:inference-profile/global.anthropic.claude-sonnet-5-5",
      "arn:aws:bedrock:<REGION>::foundation-model/anthropic.claude-sonnet-5-5*",
      "arn:aws:bedrock:::foundation-model/anthropic.claude-sonnet-5-5*",
      "arn:aws:bedrock:<REGION>:<ACCOUNT_ID>:inference-profile/global.anthropic.claude-haiku-5-5",
      "arn:aws:bedrock:<REGION>::foundation-model/anthropic.claude-haiku-5-5*",
      "arn:aws:bedrock:::foundation-model/anthropic.claude-haiku-5-5*",
      "arn:aws:bedrock:<REGION>::foundation-model/amazon.titan-embed-text-v2:0"
    ]
  }]
}
```

### Embeddings

Bito compares review comments by their embeddings, to find duplicate comments and to learn from your team's feedback. The example overlay gets the embeddings from Amazon Bedrock.

#### Choose your setup

| Your environment | Setup |
|---|---|
| Your Region offers Amazon Titan Text Embeddings V2, and the texts to embed may leave the cluster for Bedrock. This is the example overlay's set-up. | **Amazon Bedrock** |
| The cluster has no internet access, or all data must stay in the cluster. | **In the cluster** |

#### Add it to your overlay

##### Amazon Bedrock

Keep `../../components/bedrock-embeddings` in `components:`. llm-gateway calls Titan Text Embeddings V2 (`amazon.titan-embed-text-v2:0`) with its Bedrock role, in `awsBedrockRegion`. No embeddings pod runs.

- The role needs `bedrock:InvokeModel` on the model. The [permission policy](#bedrock-permission-policy) allows it.
- `awsBedrockRegion` must be a Region that offers Titan Text Embeddings V2. In a Region without it, every embedding call fails.

**OR**

##### In the cluster

In `kustomization.yaml`, replace `../../components/bedrock-embeddings` with `../../components/self-hosted-embeddings`. It runs `embeddings-ollama`, a small embeddings model in the namespace that needs about 0.5 vCPU and 1 GiB. No data leaves the cluster. With your own registry, copy its image too ([Embeddings model](#embeddings-model)).

> [!IMPORTANT]
> List one of the two components, never both. The deploy script stops if you list both.

## Step 7: Configuration settings

Your settings live in the overlay's `config.env`, one `key=value` per line. Secrets never go there: they stay in Secrets Manager ([Step 3](#step-3-provide-secrets)).

### How settings are applied

Edit `config.env` and deploy again. The services that use a changed setting restart on their own.

> [!IMPORTANT]
> Set the license and the first administrator before the first deploy. The installation keeps the workspace ID it starts with and refuses a different one later.

### Areas

| Area | What it sets | When |
|---|---|---|
| [License](#license) | Your licensed workspace, and your license server if you use one | Required, before the first deploy |
| [First administrator](#first-administrator) | Who becomes the first administrator | Before the first deploy |
| [Email service](#email-service) | Sign-in codes and invitations by email | Optional |
| [Models](#models) | The Bedrock models reviews use | Optional: the package sets them |
| [Node placement](#node-placement) | Dedicated node groups for Bito and for reviews | Optional |
| [Resources](#resources) | Review size, service CPU and memory, volume sizes | Optional |

Every key, with its default, is in the [Settings reference](#settings-reference).

### License

Your installation is licensed for one Bito workspace. It either fetches its license from your Bito license server, or an administrator pastes a license key in the web app.

#### Choose your setup

| Your environment | Setup |
|---|---|
| Your organization runs a Bito license server. | **License server** |
| Bito sends you a license key, which you paste in the web app. | **Activated in the web app** |

#### Add it to your overlay

##### License server

**You need:** the workspace ID your license server is licensed for, its address, and the access key it lists for this installation.

`kustomize/overlays/<SITE>/config.env`:

```bash
licenseWorkspaceId=<WORKSPACE_ID>
licenseEnvironment=production
licenseServerUrl=http://license-server.bito-license.svc.cluster.local:8405
licenseServerAllowHttp=true
```

- Put the access key in Secrets Manager as `license-server-access-key` ([Step 3](#step-3-provide-secrets)).
- The example is for a license server in the same cluster, installed in the `bito-license` namespace. For one in another cluster or network, give its `https://` address and set `licenseServerAllowHttp=false`.
- For a license server in the same cluster, let this namespace through its NetworkPolicy: see [Installs in the same cluster](https://github.com/gitbito/bito-license-kustomize/blob/main/docs/EKS_DEPLOYMENT_GUIDE.md#installs-in-the-same-cluster) in the license server guide.
- Give the address without a user name or password.
- If you also run Bito AI Architect, use the same workspace ID for both.
- Over `https://`, the license server must use a certificate from a publicly trusted CA. Private CAs aren't supported.

> [!WARNING]
> Over `http://` the access key travels unencrypted. Use `http://` only for a license server in the same cluster, so the key never leaves it. For any other license server, use an `https://` address and set `licenseServerAllowHttp=false` to refuse `http://`.

**OR**

##### Activated in the web app

**You need:** your Bito workspace ID: sign in to [alpha.bito.ai](https://alpha.bito.ai/home/advance-settings) and open **Advanced settings**.

`kustomize/overlays/<SITE>/config.env`:

```bash
licenseWorkspaceId=<WORKSPACE_ID>
licenseEnvironment=production
licenseServerUrl=
```

You activate the license after deploying ([Step 11](#step-11-configure-the-platform)).

#### Reference

| Setting | Value | When |
|---|---|---|
| `licenseWorkspaceId` | Your Bito workspace ID (digits) | Always |
| `licenseEnvironment` | `production` | Always |
| `licenseServerUrl` | Your license server's address | License server only. Empty: activated in the web app. |
| `licenseServerAllowHttp` | `true` (default) or `false` to accept only `https://` | License server only |

### First administrator

Once the installation is licensed, Bito creates its first administrator. Decide who that is before the first deploy.

#### Choose your setup

| Your environment | Setup |
|---|---|
| You know who will administer Bito. Recommended, and the simplest way without an email service. | **Named administrator** |
| An email service is set up, and the first person to sign in should become the administrator. | **With an email service** |

#### Add it to your overlay

##### Named administrator

`kustomize/overlays/<SITE>/config.env`:

```bash
adminEmail=<ADMIN_EMAIL>
```

One address. Their starting password is `admin-bootstrap-password` in Secrets Manager ([Step 3](#step-3-provide-secrets)); you hand it to them after deploying ([Step 11](#step-11-configure-the-platform)). Nobody else can become administrator in the meantime.

**OR**

##### With an email service

If an email service is set up ([Email service](#email-service)), you can leave `adminEmail` empty. The first person to confirm a code sent to their address becomes the administrator, so sign in yourself before you share the address.

With neither an email service nor `adminEmail`, you create the administrator with a command after deploying ([Step 11](#step-11-configure-the-platform)).

#### Reference

| Setting | Value |
|---|---|
| `adminEmail` | The first administrator's address, one address |
| `adminRecovery` | Leave empty. Used only to restore administrator access ([Day-2 operations](#day-2-operations)). |

### Email service

With an email service, Bito sends sign-in codes and invitations by email. Without one, users sign in with a password, and the administrator gives each new member a temporary one.

#### Choose your setup

| Your environment | Setup |
|---|---|
| No email service for Bito | **No email service** |
| Your own SMTP relay | **SMTP relay** |
| SendGrid, with a key from Bito | **SendGrid** |

#### Add it to your overlay

##### No email service

Leave `smtpHost` empty, and name the first administrator ([First administrator](#first-administrator)).

**OR**

##### SMTP relay

`kustomize/overlays/<SITE>/config.env`:

```bash
smtpHost=<SMTP_HOST>
smtpPort=<SMTP_PORT>
smtpFrom=Bito <bito@<YOUR_DOMAIN>>
```

If the relay needs a login or uses a private CA, put `smtp-username`, `smtp-password` and `smtp-ca-pem` in Secrets Manager ([Step 3](#step-3-provide-secrets)).

**OR**

##### SendGrid

Add the sender address and name you agreed with Bito:

`kustomize/overlays/<SITE>/config.env`:

```bash
sendgridFromEmail=<SENDER_ADDRESS>
sendgridFromName=<SENDER_NAME>
```

Put the key from Bito in Secrets Manager as `sendgrid-api-key` ([Step 3](#step-3-provide-secrets)).

#### Reference

| Setting | Value |
|---|---|
| `smtpHost`, `smtpPort` | Your relay and its port. Empty `smtpHost`: no SMTP. |
| `smtpFrom` | The sender, as `Name <address>` or an address |
| `smtpFromName` | Optional sender name |
| `smtpTlsMode` | `starttls` (default), `implicit` or `none` |
| `smtpTimeout` | Optional connection timeout |
| `sendgridFromEmail`, `sendgridFromName` | SendGrid only: the sender agreed with Bito |

### Models

The package sets the Amazon Bedrock models Bito reviews with. Keep them unless Bito recommends a change. Every model you set must be allowed by the Bedrock permission policy ([Step 6](#step-6-grant-bedrock-access)).

#### Review models

`kustomize/overlays/<SITE>/config.env`:

```bash
modelProvider=bedrock
modelSummary=global.anthropic.claude-haiku-5-5
modelReview=global.anthropic.claude-sonnet-5-5
modelCoordinator=global.anthropic.claude-sonnet-5-5
modelWorker=global.anthropic.claude-sonnet-5-5
modelRescue=global.anthropic.claude-haiku-5-5
modelGate=global.anthropic.claude-haiku-5-5
```

#### Coordinator gate

Before it posts, the review checks its findings again with the `modelGate` and `modelRescue` models, and drops the ones that don't hold up. This is on by default: fewer wrong comments, in exchange for more model calls and longer reviews. To turn it off for every review, add to `config.env` (`true` or `false` only):

```bash
coordinatorGateEnabled=false
```

A workspace changes it only with an explicit `gate_enabled` in its coordinator settings.

#### Models for individual features

You can give a feature its own model, for example a faster model for finding duplicate comments. Each key is in `config.env`, commented out. Uncomment it and set a model ID; left out, the feature uses its default.

| Key | Used for |
|---|---|
| `modelGatewayDefault` | Requests that name no model |
| `modelLearnedRules` | Applying the rules Bito learned from your team |
| `modelAdaptiveLearning` | Learning from your team's feedback |
| `modelSecurityScan` | Vulnerability and secret-scanner findings |
| `modelCodeAnalysis` | Linter, static-analysis and copy-paste findings |
| `modelCustomGuidelines` | Your custom guidelines and rules |
| `modelPrChecks` | Pull request intent and description checks |
| `modelDedupe` | Finding duplicate comments |
| `modelFindingCleanup` | Refining the final comments |

### Node placement

Run Bito on a node group of its own, and the pull request reviews on another. The overlay includes both patches, switched off.

#### Add it to your overlay

##### Bito services

Places every Bito service, database and Job on the node group you choose.

1. In `patches/node-placement.yaml`, set your node group's `nodepool` label value and taint key.
2. In `kustomization.yaml`, uncomment its three entries under `patches:`:

`kustomize/overlays/<SITE>/kustomization.yaml`:

```yaml
  - path: patches/node-placement.yaml
    target:
      kind: Deployment
  - path: patches/node-placement.yaml
    target:
      kind: StatefulSet
  - path: patches/node-placement.yaml
    target:
      kind: Job
```

> [!IMPORTANT]
> Give this node group nodes in the Availability Zones of the database volumes ([Step 4](#step-4-configure-storage)).

**OR**

##### Reviews

Places the pull request reviews, which Bito starts as Jobs while it runs.

1. In `patches/integration-service.yaml`, set the node selector and the tolerations:

`kustomize/overlays/<SITE>/patches/integration-service.yaml`:

```yaml
            - name: k8s_job.node_selector
              value: "nodepool=<REVIEW_NODE_LABEL>"
            - name: k8s_job.tolerations
              value: '[{"key":"<REVIEW_TAINT_KEY>","operator":"Equal","value":"true","effect":"NoSchedule"}]'
```

2. In `kustomization.yaml`, uncomment its entry under `patches:`:

`kustomize/overlays/<SITE>/kustomization.yaml`:

```yaml
  - path: patches/integration-service.yaml
    target:
      kind: Deployment
      name: integration-service
```

> [!WARNING]
> Keep the tolerations value in single quotes. In double quotes, the overlay no longer builds.

### Resources

Change how much CPU and memory a review gets, size a service, or change volume sizes.

#### Review size

Each pull request review runs as its own Job. Set its size in `patches/integration-service.yaml`, and switch the patch on as in [Node placement](#node-placement).

| Setting | Default |
|---|---|
| `k8s_job.cpu.request`, `k8s_job.cpu.limit` | `2`, `4` |
| `k8s_job.memory.request`, `k8s_job.memory.limit` | `4Gi`, `8Gi` |

#### A service's CPU and memory

Add a patch that sets `resources` on the service's Deployment, in the same form as `patches/integration-service.yaml`.

#### Volume sizes

- **Shared volumes:** in `patches/storage-rwx.yaml`. They can grow later if the storage class allows expansion.
- **Database volumes:** patch the StatefulSet's `volumeClaimTemplates` before the first deploy. They can't be changed afterwards.

## Step 8: Validate the overlay

Build the overlay on your workstation and check it before you deploy. Nothing here touches the cluster.

### Check for leftover placeholders

```bash
kubectl kustomize kustomize/overlays/<SITE> | grep -nE 'CHANGE_ME|<[A-Za-z_-]+>'
```

No output means every placeholder is filled in, both the package's `CHANGE_ME` values and the `<PLACEHOLDERS>` from this guide's snippets. Otherwise each line shows one that is left, usually in `config.env`, `onprem-config.json`, `patches/ingress.yaml` or the role in `kustomization.yaml`.

### Review the build

```bash
kubectl kustomize kustomize/overlays/<SITE> | less
```

Check that your host appears on the Ingress and that the role ARNs are yours. With Secrets Manager, the output holds no Secret: the secrets arrive from Secrets Manager when you deploy.

## Step 9: Deploy

Run the deploy script with your overlay. It checks everything first, then applies the overlay and waits until every service is running.

### Before you deploy

Make sure these are in place:

- The secret in Secrets Manager and its IAM role, or the Secrets you created yourself ([Step 3](#step-3-provide-secrets))
- The External Secrets Operator (Secrets Manager only), the EFS and EBS CSI drivers, and the storage classes ([Step 4](#step-4-configure-storage))
- The DNS record and the certificate ([Step 5](#step-5-configure-ingress))
- The Bedrock role, with its Pod Identity association or its IRSA trust policy ([Step 6](#step-6-grant-bedrock-access))
- A validated overlay ([Step 8](#step-8-validate-the-overlay))

### Deploy

```bash
scripts/kustomize-apply.sh kustomize/overlays/<SITE>
```

The first deploy downloads large images, about 1.5 GB for reviews. The script waits up to 15 minutes; to wait longer:

```bash
TIMEOUT=20m scripts/kustomize-apply.sh kustomize/overlays/<SITE>
```

> [!NOTE]
> During the first deploy, some pods restart a few times while the database starts. They settle once it's ready, and the script waits for them.

<details>
<summary>What the script does</summary>

1. Builds the overlay, and stops if a placeholder is left.
2. Creates the namespace if it doesn't exist.
3. Checks that every secret the services need is available, and stops otherwise, naming what is missing.
4. Copies the secrets from Secrets Manager and waits up to 5 minutes for them.
5. Applies the overlay. It replaces the database set-up Job, which runs on every deploy.
6. Waits for the database set-up and for every service to be running.

The script deletes nothing else. Run it again at any time: it applies only what changed.

</details>

<details>
<summary>If the run stops</summary>

The script prints what stopped it. Fix that and run the same command again. [Troubleshooting](#troubleshooting) lists the common messages.

</details>

## Step 10: Verify the deployment

Confirm the secrets arrived, every pod is running, Bedrock access and the embeddings work, and the web app answers on your host.

### Check secrets and pods

```bash
kubectl -n bito get externalsecret
kubectl -n bito get pods
```

With Secrets Manager, all six ExternalSecrets show `SecretSynced` and `True`. Every pod is `Running` and ready.

### Check Bedrock access

```bash
kubectl -n bito logs deploy/llm-gateway | grep -E 'bedrock credentials mode|provider registered'
```

The output shows the credentials source (`CredentialsEndpointProvider` with Pod Identity, or your role ARN with IRSA), then `provider registered` for `bedrock`.

### Check the embeddings

With embeddings on Bedrock, ask llm-gateway for an embedding. The request names an OpenAI model on purpose: with no OpenAI key, llm-gateway sends it to Titan Text Embeddings V2.

```bash
kubectl -n bito run embeddings-check --rm -i --restart=Never --image=curlimages/curl -- \
  curl -s -o /dev/null -w '%{http_code}\n' -X POST http://llm-gateway:6060/v1/embeddings \
  -H 'Content-Type: application/json' \
  -d '{"wsId":1,"provider":"OPEN_AI","modelName":"text-embedding-3-small","inputs":["hello"]}'
kubectl -n bito logs deploy/llm-gateway --since=5m | grep 'embedding fallback applied'
```

The first command prints `200`. The log line shows `"to":"bedrock"` and `"model":"amazon.titan-embed-text-v2:0"`. On `502`, see [Troubleshooting](#bedrock-and-images). With your own registry, use a curl image from it.

### Call the web app

```bash
curl -sS -o /dev/null -w '%{http_code}\n' https://<HOST>/
curl -sS https://<HOST>/auth/api/license/status | jq '{state, usable, reason, source, workspace_id, admin_email}'
```

The first command prints `200`. The license status needs no sign-in: `workspace_id` and `admin_email` show your settings. `usable` is `false` until you license the installation in the next step. With a license server, `usable` turns `true` by itself once the key is fetched, and `reason` explains any delay.

> [!NOTE]
> Bito isn't licensed or connected to Git yet. Continue with [Configure the platform](#step-11-configure-the-platform).

## Step 11: Configure the platform

License the installation, sign in as the administrator, and connect your Git provider. Then open a pull request to see your first review.

### License the installation

Open `https://<HOST>`. While the installation has no license, the web app opens on the license screen, without sign-in.

#### License server

The installation fetches its license when it starts; there's no activation screen. If the fetch fails, the license screen says why, for example "No free installation slot on the license server". Fix that on the license server, then press **Fetch license**.

**OR**

#### Activated in the web app

1. Copy the activation code the license screen shows.
2. Send it to your Bito contact.
3. Paste the license key they send back.

This prints `true` once the installation is licensed:

```bash
curl -sS https://<HOST>/auth/api/license/status | jq .usable
```

### Sign in as the administrator

#### Named administrator

Bito creates the account for `adminEmail`. Read the starting password and give it to that person:

```bash
kubectl -n bito get secret auth-admin-bootstrap -o jsonpath='{.data.password}' | base64 -d
```

They sign in with it within 72 hours and choose their own password. If the 72 hours pass, restore access with `scripts/admin-recovery.sh` ([Restore administrator access](#restore-administrator-access)).

**OR**

#### With an email service

If an email service is set up, sign in right away as the person who should be the administrator, before you share the address. The first person to confirm an emailed code becomes the administrator.

**OR**

#### No email service and no named administrator

Create the administrator with this command. It prints a temporary password once, and refuses if an administrator already exists:

```bash
kubectl -n bito exec deploy/auth-service -- /opt/bito/auth-service/auth-service create-admin --email <ADMIN_EMAIL>
```

The administrator signs in with it and chooses their own password.

From then on, nobody can sign up on their own: the administrator adds members.

<details>
<summary>No administrator appeared</summary>

```bash
kubectl -n bito logs deploy/auth-service | grep 'first admin'
```

The log line says why, for example an empty `adminEmail` or a starting password that's too weak.

</details>

### Connect your Git provider

1. Connect your Git provider with an access token: GitHub.com or GitHub Enterprise Server, GitLab.com or GitLab self-managed, Bitbucket Cloud or Bitbucket Data Center. Bito registers its webhooks at your `integrationBaseUrl`.
2. Add your team on the Members page. With an email service, members get an invitation by email. Without one, Bito shows a temporary password for each new member once; share it with them.
3. Open a pull request. Bito posts its review as comments.

To watch the review run:

```bash
kubectl -n bito get jobs -w
```

A `cra-review-<id>` Job appears and turns Complete when the comments are posted.

## Container images

The package pulls its images from Docker Hub: Bito's from `docker.io/bitoai`, including `ollama-nomic` (Ollama with the embeddings model inside, used only with embeddings in the cluster), plus MySQL, Redis, Apache Kafka, Qdrant and busybox. `VERSION` lists each one with its tag.

### Choose your setup

| Your environment | Setup |
|---|---|
| Your nodes reach Docker Hub. | **Docker Hub** |
| You copy the images to your own registry, such as Amazon ECR. | **Your own registry** |
| Your registry needs a login. | **Registry with a login** |

### Add it to your overlay

#### Docker Hub

Nothing to change. Docker Hub needs no login for these images.

**OR**

#### Your own registry

<details>
<summary>Copy the images</summary>

Copy every image listed in `VERSION`, with all its architectures, for example with `crane copy` or `skopeo copy --all`.

</details>

##### Add to your overlay

Add one entry per image. The review Jobs use the same image as the `cra` service, so one `go-cra` entry covers both.

`kustomize/overlays/<SITE>/kustomization.yaml`:

```yaml
images:
  - name: docker.io/bitoai/go-cra
    newName: <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/bitoai/go-cra
  - name: mysql
    newName: <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/library/mysql
```

Nodes pull from ECR in the same account with their own role.

**OR**

#### Registry with a login

Map the images as in **Your own registry**. Then add your pull secret to the ServiceAccounts the pods run as: `default`, `llm-gateway` and `platform-chart-qdrant`.

### Node architecture

Every image is published for amd64 and arm64. When you copy images, keep both architectures, or at least the one your nodes use. A missing architecture makes pods fail with `exec format error`.

### Embeddings model

With [embeddings in the cluster](#embeddings), the `self-hosted-embeddings` component runs `bitoai/ollama-nomic`: Ollama with the embeddings model inside. It downloads nothing when it starts, so it also works in a cluster without internet access. Copy and map it like the other Bito images (`- name: docker.io/bitoai/ollama-nomic`). With embeddings on Bedrock, you don't need this image.

## Settings reference

The keys of your overlay's `config.env`.

### Platform

| Key | Default | What it sets |
|---|---|---|
| `webUiHost`, `webUiExternalUrl`, `appBaseUrl`, `integrationBaseUrl` | placeholder | Your host and addresses ([Step 2](#step-2-create-the-overlay)) |
| `awsRegion` | placeholder | The Region of the cluster and the Secrets Manager secret |
| `awsBedrockRegion` | placeholder | The Region Bito calls Bedrock in |
| `awsRoleArn` | empty | The Bedrock role, with IRSA only ([Step 6](#step-6-grant-bedrock-access)) |
| `coordinatorGateEnabled` | `true` | The review checks its findings again before posting them ([Coordinator gate](#coordinator-gate)). `false` turns it off. |
| `egressAllowHosts` | empty | Private hosts Bito may reach, for a self-hosted Bito AI Architect: `host` or `*.suffix`, optionally with `:port`, comma-separated |
| `secretsManagerArn` | empty | Leave empty |
| `dedupeThresholdLow`, `dedupeThresholdHigh` | Set by the embeddings component: `0.22`, `0.52` on Bedrock; `0.77`, `0.87` in the cluster | How alike two review comments must be to count as duplicates. Each embeddings model needs its own values. Change only if Bito support asks. |

### Models

| Key | Default | What it sets |
|---|---|---|
| `modelProvider`, `modelSummary`, `modelReview`, `modelCoordinator`, `modelWorker`, `modelRescue`, `modelGate` | set by the package | The review models ([Models](#models)) |
| `modelGatewayDefault`, `modelLearnedRules`, `modelAdaptiveLearning`, `modelSecurityScan`, `modelCodeAnalysis`, `modelCustomGuidelines`, `modelPrChecks`, `modelDedupe`, `modelFindingCleanup` | empty | A model for one feature. Empty: the feature's default. |

### License, administrator and email service

- [License](#license): `licenseWorkspaceId`, `licenseEnvironment`, `licenseServerUrl`, `licenseServerAllowHttp`
- [First administrator](#first-administrator): `adminEmail`, `adminRecovery`
- [Email service](#email-service): `smtpHost`, `smtpPort`, `smtpFrom`, `smtpFromName`, `smtpTlsMode`, `smtpTimeout`, `sendgridFromEmail`, `sendgridFromName`

## Validated configuration

Bito validated this release end to end on this set-up, with every pull request review posted.

| Area | Validated with |
|---|---|
| Cluster | Amazon EKS, Kubernetes 1.35, amd64 nodes |
| Bedrock | EKS Pod Identity, with `global.anthropic.claude-sonnet-5-5` and `global.anthropic.claude-haiku-5-5` |
| Secrets | AWS Secrets Manager through External Secrets Operator 1.1.0, with an IRSA role |
| Storage | EFS (`efs-sc`, access points) and gp3 |
| Ingress | AWS Load Balancer Controller (ALB), HTTPS |
| Nodes | Bito on one dedicated node group, reviews on another |
| Embeddings | The model in the cluster (`self-hosted-embeddings`). Embeddings on Bedrock, the example overlay's default, were checked on one EKS cluster in `us-east-2`, not in a full end-to-end test. |

## Day-2 operations

Change settings, rotate secrets, restore administrator access, renew the license, upgrade, and uninstall.

### Change a setting

Edit `config.env` or a patch, commit it, and deploy again. The services that use the changed value restart on their own.

```bash
scripts/kustomize-apply.sh kustomize/overlays/<SITE>
```

### Rotate a secret

Change the value in Secrets Manager. Bito picks it up within an hour; to copy it at once:

```bash
kubectl -n bito annotate externalsecret <name> force-sync="$(date +%s)" --overwrite
```

| Value | Then |
|---|---|
| A database password (not `mysql-root-password`) | Copy `platform-chart-mysql-users`, deploy again so the database takes the new password, then restart the services that use it. Restarting first locks them out of the database. |
| `license-server-access-key` | Copy `license-server-access`, then `kubectl -n bito rollout restart deployment/auth-service` |
| SMTP login, CA or SendGrid key | Copy `auth-credentials`. Bito uses the new value within a minute or two, without a restart. |
| `access-key-cache-signing-key` | Copy `platform-secrets`, then restart auth-service, analytics and integration-service together: `kubectl -n bito rollout restart deployment/auth-service deployment/analytics deployment/integration-service`. Every user is signed out once. |
| Any other value | Copy its Secret, then restart the services that use it with `kubectl -n bito rollout restart deployment/<name>` |

> [!WARNING]
> Never rotate `encryption-key`, `webhook-secret` or `mysql-root-password`.

### Restore administrator access

When no administrator can sign in, because they left, forgot their password or are locked out, make an address the administrator again:

```bash
scripts/admin-recovery.sh --email <address> kustomize/overlays/<SITE>
```

The script sets a new starting password in Secrets Manager, updates `config.env`, and deploys. Expect a minute or two without the web app. Then give the new administrator the starting password as in [Step 11](#step-11-configure-the-platform). The previous administrator keeps the role until someone removes it.

> [!IMPORTANT]
> Commit the changed `config.env`, or the next deploy from another copy of the overlay undoes it.

<details>
<summary>Do it by hand</summary>

Follow this order:

1. Put a new `admin-bootstrap-password` in `bito-cra/platform`: at least 12 characters, with 3 of uppercase, lowercase, digit and symbol.
2. Copy it to the cluster:

   ```bash
   kubectl -n bito annotate externalsecret auth-admin-bootstrap force-sync="$(date +%s)" --overwrite
   ```

3. Check the cluster holds the new value:

   ```bash
   kubectl -n bito get secret auth-admin-bootstrap -o jsonpath='{.data.password}' | base64 -d
   ```

4. Only then, in `config.env`, set `adminEmail` and raise `adminRecovery` by one (`1` the first time), and deploy.

If you deploy before the new password reaches the cluster, the old password is used.

</details>

### Change the email service settings

Sender and relay settings: edit `config.env` and deploy again. SMTP login, CA or SendGrid key: change it in Secrets Manager as in [Rotate a secret](#rotate-a-secret).

### Renew the license

#### License server

Your license server's administrator loads the renewed key there. Then an administrator chooses **Refresh license** in **Workspace Settings → License**.

**OR**

#### Activated in the web app

In **Workspace Settings → License**, an administrator chooses **Request renewal**, which emails Bito support the activation code, then **Renew license** to paste the new key.

Before the end date, administrators see a notice. After it, a grace period follows with a banner; then sign-in, reviews and integrations stop until the license is renewed.

### Upgrade

1. Download and unpack the new package next to the old one ([Step 1](#step-1-download-the-package)).
2. Copy your overlay folder into the new package's `kustomize/overlays/`.
3. Read `CHANGES.md`, and make any change it lists for the example overlay in yours too, along with any new secret values it lists.
4. Deploy from the new package.

An upgrade removes nothing: if a release no longer includes an object, delete it yourself.

#### From 1.2.10

Release 1.2.11 makes two values of the secret required: `internal-service-token` and `access-key-cache-signing-key`, which must be at least 32 characters. Without `internal-service-token`, auth-service and integration-service don't start. Without `access-key-cache-signing-key`, auth-service, analytics and integration-service don't start. If you installed or upgraded to 1.2.10 with this guide's commands or `gen-secrets.sh`, both already qualify.

With Secrets Manager:

1. From the new package, write the values your installation runs with to a file. The script adds a missing value, and replaces an `access-key-cache-signing-key` shorter than 32 characters:

   ```bash
   scripts/gen-secrets.sh --aws-secret bito-cra-platform.json --from-cluster bito
   ```

2. Load the file into `bito-cra/platform`, then delete it:

   ```bash
   aws secretsmanager put-secret-value --region <REGION> --secret-id bito-cra/platform \
     --secret-string file://bito-cra-platform.json
   shred -u bito-cra-platform.json 2>/dev/null || rm -P bito-cra-platform.json
   ```

3. Copy the new values into the cluster now. Otherwise they arrive with the next hourly sync, after the deploy:

   ```bash
   kubectl -n bito annotate externalsecret platform-secrets force-sync="$(date +%s)" --overwrite
   ```

4. Deploy from the new package.

With Secrets you create yourself, check the length of both keys:

```bash
for k in internal-service-token access-key-cache-signing-key; do
  printf '%s: ' "$k"
  kubectl -n bito get secret platform-secrets -o jsonpath="{.data.$k}" | base64 -d | tr -d '[:space:]' | wc -c
done
```

If `internal-service-token` prints 0, add it:

```bash
kubectl patch secret platform-secrets -n bito --type merge -p "{\"stringData\":{\"internal-service-token\":\"$(openssl rand -hex 24)\"}}"
```

If `access-key-cache-signing-key` prints less than 32, set a new one:

```bash
kubectl patch secret platform-secrets -n bito --type merge -p "{\"stringData\":{\"access-key-cache-signing-key\":\"$(openssl rand -hex 32)\"}}"
```

Then deploy from the new package.

After you deploy:

- **Everyone signs in again:** the upgrade signs every user out once, and sign-in codes not used yet stop working. Upgrade when no reviews are running: a review that starts while the services restart can fail.
- **GitHub:** Bito needs to create the GitHub webhooks again. Disconnecting a GitHub integration removes its repositories' review settings, so note them first. Then, for each GitHub integration connected with a token, disconnect it in Bito, connect it again, turn its repositories back on and re-apply their review settings. Saving a repository again isn't enough. If you added a GitHub.com App yourself, set its webhook secret on GitHub to your `webhook-secret` value. A GitHub Enterprise App created from Bito's setup page needs no change. Other Git providers need no change.

Also in this release:

- **Coordinator gate on:** reviews now check their findings again before posting them, also on installations that didn't before. Reviews make more model calls and take longer. To keep it off, add `coordinatorGateEnabled=false` to `config.env` before you deploy ([Coordinator gate](#coordinator-gate)).
- Five images change: `go-cra`, `auth-service`, `analytics`, `integration` and `web-ui`. With your own registry, copy the new tags first ([Container images](#container-images)).
- Your overlay needs no change, unless you keep the coordinator gate off.

#### From 1.2.9

Do these steps, then the steps under [From 1.2.10](#from-1210).

Release 1.2.10 adds two values to the secret: `internal-service-token` and `access-key-cache-signing-key`. Add both before you deploy. Each one is a random string. Changing `access-key-cache-signing-key` later signs every user out once.

With Secrets Manager:

1. From the new package, write the values your installation runs with to a file. The script adds the two new ones:

   ```bash
   scripts/gen-secrets.sh --aws-secret bito-cra-platform.json --from-cluster bito
   ```

2. Load the file into `bito-cra/platform`, then delete it:

   ```bash
   aws secretsmanager put-secret-value --region <REGION> --secret-id bito-cra/platform \
     --secret-string file://bito-cra-platform.json
   shred -u bito-cra-platform.json 2>/dev/null || rm -P bito-cra-platform.json
   ```

3. Deploy from the new package.

Without the two properties, `platform-secrets` stops syncing.

With Secrets you create yourself, add the two keys, then deploy:

```bash
kubectl patch secret platform-secrets -n bito --type merge -p "{\"stringData\":{\"internal-service-token\":\"$(openssl rand -hex 24)\"}}"
kubectl patch secret platform-secrets -n bito --type merge -p "{\"stringData\":{\"access-key-cache-signing-key\":\"$(openssl rand -hex 32)\"}}"
```

From 1.2.11 both keys are required. Without `internal-service-token`, auth-service and integration-service don't start. Without `access-key-cache-signing-key`, auth-service, analytics and integration-service don't start.

Also in this release:

- Five images change: `analytics`, `auth-service`, `integration`, `web-ui` and `go-cra`. With your own registry, copy the new tags first ([Container images](#container-images)).
- Your overlay needs no change. Seven services restart once.
- `GET /analytics/reporting/cra/analytics/summary` is gone. Use `GET /analytics/reporting/v1/cra/analytics/summary` with an API access key. The API reference is at `https://<HOST>/analytics/reporting/docs/`.
- analytics adds two database indexes when it starts. The tables stay writable while the indexes build.

#### From 1.2.8

Do the steps under [From 1.2.9](#from-129) too.

The 1.2.9 example overlay gets the embeddings from Amazon Bedrock (`bedrock-embeddings`). An overlay copied from 1.2.8 lists `self-hosted-embeddings` and keeps working without change. Don't copy this change unless you want the embeddings on Bedrock.

To move the embeddings to Bedrock:

1. Allow Titan Text Embeddings V2 in the role's policy, and check that `awsBedrockRegion` offers it ([Embeddings](#embeddings)).
2. In `kustomization.yaml`, replace `../../components/self-hosted-embeddings` with `../../components/bedrock-embeddings`, and deploy.
3. Restart llm-gateway:

   ```bash
   kubectl -n bito rollout restart deployment/llm-gateway
   ```

4. Delete the two Qdrant collections that hold the old embeddings. Titan Text Embeddings V2 writes vectors of another size. Adaptive learning creates both collections again the next time it runs.

   ```bash
   kubectl -n bito run qdrant-delete --rm -i --restart=Never --image=curlimages/curl --command -- sh -c \
     'sleep 2; for c in al_threads al_clusters; do curl -s -X DELETE http://platform-chart-qdrant:6333/collections/$c; echo; done'
   ```

   Each line shows `"result":true`. With your own registry, use a curl image from it.

5. Delete the objects of the embeddings in the cluster. The deploy script doesn't delete them:

   ```bash
   kubectl -n bito delete deployment,service,networkpolicy embeddings-ollama
   ```

### Back up

Back up the MySQL database (workspaces, users, rules, review history) and Qdrant. The package doesn't take backups.

### Uninstall

If your license comes from a license server and you'll delete the data, first free this installation's slot, while Bito is still running:

```bash
kubectl -n bito exec deploy/auth-service -- /opt/bito/auth-service/auth-service license release
```

It prints `"released":true`. Then remove Bito:

```bash
kubectl delete -k kustomize/overlays/<SITE>
```

What remains afterwards:

- **Database volumes stay.** Kubernetes keeps the claims of the MySQL, Redis, Kafka and Qdrant StatefulSets, with their data. A reinstall reuses them, so it needs the same secret values: new database passwords would lock the services out.
- **Secrets:** the ones the External Secrets Operator created are deleted with their ExternalSecrets. The ones you created yourself stay.
- The secret in Secrets Manager stays.

For a clean removal, delete the remaining claims too. Whether their data is deleted depends on your storage classes' reclaim policy ([Step 4](#step-4-configure-storage)):

```bash
kubectl -n bito get pvc
kubectl -n bito delete pvc --all
```

## Troubleshooting

Find the symptom, check the likely cause, and use the command or page in the last column.

### Deploy and secrets

| Symptom | Likely cause | Check |
|---|---|---|
| Deploy stops: `CHANGE_ME placeholders left` | A value isn't filled in | The lines the script prints; [Step 8](#step-8-validate-the-overlay) |
| Deploy stops: `key ... of Secret ...: not provided by the overlay` | The Bedrock component (`aws-pod-identity` or `aws-iam-role`) or another component is missing from the overlay | [Choose your options](#choose-your-options) |
| Deploy stops: `External Secrets Operator is not installed` | The operator is missing, or older than 0.16 | `kubectl get crd externalsecrets.external-secrets.io` |
| Deploy stops: `adminRecovery` refused | It must be empty or a whole number from 1 to 999999 | `config.env` |
| ExternalSecret not ready: `secret does not exist at provider` | Wrong secret name or Region | `kubectl -n bito describe externalsecret <name>` |
| ExternalSecret not ready: access denied | The role ARN, its trust policy (`system:serviceaccount:bito:bito-external-secrets`) or its permission policy | The same command, and the operator's log |
| A Secret is missing keys | A property is missing from `bito-cra/platform` | [Step 3, Reference](#step-3-provide-secrets) |
| Pods in `CreateContainerConfigError` | A Secret or key is missing, for example `internal-service-token` or `access-key-cache-signing-key` | `kubectl -n bito describe pod <pod>`; [Step 3, Reference](#step-3-provide-secrets) |
| auth-service, analytics or integration-service restarts with `session signing secret is missing or too short` | `access-key-cache-signing-key` is shorter than 32 characters | [From 1.2.10](#from-1210) |
| The overlay stops building after you set review placement | The tolerations value is in double quotes | [Node placement](#node-placement) |

### Storage

| Symptom | Likely cause | Check |
|---|---|---|
| Claims Pending | A storage class or CSI driver is missing, or the class name differs | `kubectl -n bito describe pvc <claim>` |
| Pods stuck in `ContainerCreating` with a mount error | No EFS mount target in the node's zone, or port 2049 blocked | `kubectl -n bito describe pod <pod>` |
| A database pod Pending after a node change, with a volume node affinity conflict | Its EBS volume is in another Availability Zone | [Step 4](#step-4-configure-storage) |

### Bedrock and images

| Symptom | Likely cause | Check |
|---|---|---|
| Bedrock calls fail with access denied | The Pod Identity association is missing, the trust policy is wrong, or a model isn't allowed by the permission policy | `kubectl -n bito logs deploy/llm-gateway` |
| llm-gateway shows no `bedrock` provider | The association was created after the pod started | Restart llm-gateway ([Step 6](#step-6-grant-bedrock-access)) |
| Pods crash with `exec format error` | A copied image lacks your nodes' architecture | [Container images](#container-images) |
| Embedding calls fail with 502, embeddings in the cluster | `embeddings-ollama` isn't ready, for example its image couldn't be pulled | `kubectl -n bito describe pod -l app=embeddings-ollama`, `kubectl -n bito logs deploy/embeddings-ollama` |
| Embedding calls fail with 502, embeddings on Bedrock | `awsBedrockRegion` doesn't offer Titan Text Embeddings V2 (the log shows `ValidationException: The provided model identifier is invalid`), or the role's policy doesn't allow it (access denied) | `kubectl -n bito logs deploy/llm-gateway \| grep 'bedrock invoke embedding failed'` |

### Reviews and webhooks

| Symptom | Likely cause | Check |
|---|---|---|
| A review Job stays Pending | Its node selector or tolerations match no node | `kubectl -n bito describe pod -l job-name=cra-review-<id>` |
| No review when a pull request opens | Your Git server can't reach `integrationBaseUrl`, or the ingress rejects large webhooks | Your ingress controller's log; [Step 5](#step-5-configure-ingress) |
| No review for GitHub pull requests after upgrading to 1.2.11 | The GitHub integration wasn't connected again after the upgrade | [From 1.2.10](#from-1210) |

### License and sign-in

| Symptom | Likely cause | Check |
|---|---|---|
| License key refused, or the license status shows another `workspace_id` | The key is for another workspace, or `licenseWorkspaceId` changed after the first deploy. The installation keeps its first workspace ID. | `curl https://<HOST>/auth/api/license/status` |
| License screen: no free installation slot, access key not accepted, license server unreachable, or no license for this workspace | Shown on the screen | Follow the steps on the screen, then press **Fetch license** |
| Certificate error reaching the license server | Its certificate isn't from a publicly trusted CA. Private CAs aren't supported. | [License](#license) |
| No administrator after licensing | `adminEmail` is empty, or the starting password is empty or too weak | `kubectl -n bito logs deploy/auth-service \| grep 'first admin'` |
| No sign-in emails | `smtpHost` is empty, or the relay refuses the login or TLS mode | `kubectl -n bito logs deploy/auth-service \| grep 'email not sent'` |
| The license reads as invalid after a node clock change | A node's clock went back by more than two days | Keep node clocks synchronized with NTP |

## Known limitations

| Area | Limitation |
|---|---|
| Node architecture | The images are published for arm64 (Graviton), but Bito has validated this release on amd64 nodes only. |
| Pod Security | The pods meet the `baseline` level, not `restricted`. |
| Embeddings on Bedrock | Bito has validated this release end to end with the embeddings in the cluster. Embeddings on Bedrock, the example overlay's default, were checked on one EKS cluster in `us-east-2`. |
| Failed embedding calls | When an embedding call to Bedrock fails, the review counts the finding as a duplicate and doesn't post it. llm-gateway logs `bedrock invoke embedding failed`. |

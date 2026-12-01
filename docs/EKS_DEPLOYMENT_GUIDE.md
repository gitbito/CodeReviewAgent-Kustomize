# Deploying Bito Code Review Agent on Amazon EKS

This guide takes a platform engineer from an empty namespace to a working Bito
Code Review Agent (CRA) on Amazon EKS, using the Kustomize package. No Helm is
needed. Every credential comes from AWS Secrets Manager, and Amazon Bedrock is
reached through an IAM role, so no access key and no password is ever written
into the package or your Git repository.

The package's example overlay is already set up for EKS. You fill in your
host, Region and role, and create the AWS resources it expects. Section 16 lists
the configuration this guide was tested with.

## Placeholders

Replace every placeholder, angle brackets included. No value in this guide is a
real account, role, host or credential.

| Placeholder | Meaning |
|---|---|
| `<ACCOUNT_ID>` | Your AWS account id |
| `<REGION>` | The AWS Region of the cluster, the secret and Bedrock |
| `<CLUSTER>` | The EKS cluster name |
| `<OIDC_PROVIDER>` | The cluster's OIDC issuer without `https://`, for example `oidc.eks.<REGION>.amazonaws.com/id/<ID>` |
| `<VERSION>` | The package version |
| `<SITE>` | A name for your overlay directory, for example `prod` |
| `<HOST>` | The host name users open, for example `bito.example.internal` |
| `<BEDROCK_ROLE>` | The IAM role llm-gateway uses for Bedrock |
| `<SECRETS_READER_ROLE>` | The IAM role the External Secrets Operator uses, for example `bito-cra-secrets-reader` |
| `<EFS_ID>` | Your EFS file system id |
| `<LABEL_VALUE>`, `<TAINT_KEY>` | The label and taint of a node group you dedicate to Bito (section 10, optional) |

The namespace in every example is `bito`.

## Steps at a glance

1. Make the choices in section 1.
2. Put the prerequisites in place (section 2).
3. Get and extract the package (section 3).
4. Create the Bedrock role (section 4).
5. Create the secret in Secrets Manager, with the license-server and email values you use, and its IAM role (section 5).
6. Create the storage classes (section 6).
7. Prepare ingress, DNS and TLS (section 7), and images if you mirror them (section 8).
8. Write the overlay, including the license, first administrator and email settings (section 9).
9. Apply and verify (sections 11 and 12).
10. License the installation, hand the first administrator their starting password, and connect your Git provider (section 13).

## What you install

Everything runs in one namespace.

| Workload | Kind | What it does |
|---|---|---|
| `web-ui` | Deployment | The browser app. Its nginx also forwards `/integration/`, `/auth/` and `/analytics/` to the services below, so it's the only thing you expose. |
| `integration-service` | Deployment | Git provider integration, webhooks, workspace settings. Starts one Kubernetes Job per pull request review. |
| `cra` | Deployment | The review engine's control process. |
| `llm-gateway` | Deployment | The only pod that calls the LLM provider. With Bedrock it holds the IAM role. |
| `auth-service`, `analytics`, `adaptive-learning` | Deployments | Sign-in, review analytics, learned review rules. |
| `embeddings-ollama` | Deployment | Text embeddings (nomic-embed-text) for review dedupe, acceptance scoring and adaptive learning. |
| `platform-chart-mysql`, `-redis`, `-kafka`, `-qdrant` | StatefulSets | Bundled MySQL 8.4, Redis 7.2, Kafka 4.3 and Qdrant 1.15. |
| `platform-chart-mysql-init` | Job | Creates the databases and accounts. Runs again on every apply and is safe to repeat. |
| `cra-review-<id>` | Job, one per review | Started by integration-service. Runs the go-cra image, posts the review, then exits. |

The per-review Jobs are created by integration-service at runtime, not by the
package, which is why their node placement and size are set as
integration-service settings (section 10).

## 1. Decide before you start

| Choice | Options | This guide | Set in |
|---|---|---|---|
| How llm-gateway reaches Bedrock | EKS Pod Identity (`aws-pod-identity`) or IRSA (`aws-iam-role`). They're alternatives: set up one. | Pod Identity, the overlay's default | Section 4, and the components in the overlay's `kustomization.yaml` (section 9) |
| Where the credentials live | AWS Secrets Manager through the External Secrets Operator (`external-secrets`), or Kubernetes Secrets you create yourself | Secrets Manager | Section 5 |
| Shared storage | EFS through a storage class | EFS | Section 6 |
| Ingress | Your own controller, any kind | Yours | Section 7 |
| Embeddings | In-cluster Ollama (`self-hosted-embeddings`), or an OpenAI key | In-cluster | The components in the overlay (section 9) |
| How the installation gets its license | Activated in the UI with a key from Bito, or fetched from your Bito license server | Activated in the UI | `config.env` (section 9.1); a license server's access key in Secrets Manager (section 5.2) |
| First administrator | `adminEmail` (one address, with a starting password from Secrets Manager), or the first person to sign in with an emailed code | `adminEmail` | `adminEmail` in `config.env` (section 9.1); the starting password in Secrets Manager (section 5.1) |
| Email for sign-in codes and invitations | None (password sign-in; admins hand out temporary passwords), your SMTP relay, or SendGrid with a key from Bito | None | `config.env` (section 9.1); SMTP login, CA and SendGrid key in Secrets Manager (section 5.2) |

Use one of `aws-pod-identity` and `aws-iam-role`, never both. With either of
them, list `gateway-routing` too: the review engine and the review Jobs then
hold no LLM credentials at all and send every call through llm-gateway.

Without email, set `adminEmail`: it's the only way to get the first administrator
without running a command in the pod. With a license server, the installation's
`licenseWorkspaceId` must be the one the license server is licensed for (and the
one Bito AI Architect uses, if you run it).

The `external-secrets` component needs one of the two IAM-role components. Its
secret holds no AWS keys, so without a role llm-gateway would look for access
keys it never gets, and the apply script stops with a message saying so.

## 2. Prerequisites

### 2.1 On the workstation or pipeline

| Tool | Why |
|---|---|
| `kubectl` 1.27 or later | Builds the overlay (built-in Kustomize v5) and applies it |
| bash | `scripts/kustomize-apply.sh` and `scripts/gen-secrets.sh` (bash 3.2, the macOS default, works) |
| AWS CLI v2 | The IAM roles, the Pod Identity association, the secret |
| `sha256sum` or `shasum` | Checking the package |
| `jq` and `curl` | The license status check (sections 12 and 13) and `scripts/admin-recovery.sh` |

### 2.2 Cluster and AWS

| Needed for | What | Without it |
|---|---|---|
| Every install | Kubernetes 1.28 or later. About 8 vCPU and 32 GiB free for the services, plus 2 to 4 vCPU and 4 to 8 GiB for each review running at the same time | Pods stay Pending |
| Every install | x86-64 (amd64) or Graviton (arm64) nodes. Every image in this release is published for both; the tested configuration is amd64 (section 16) | Pods fail with `exec format error` |
| Every install | The namespace allows the `baseline` Pod Security level. Kafka's init container runs as root, so `restricted` refuses it | Kafka is refused |
| Every install | The deployer may create Role and RoleBinding in the namespace: integration-service starts the review Jobs through the Role `aem-k8s-job-manager` | The apply fails on the Role |
| Pod Identity | The EKS Pod Identity Agent add-on | llm-gateway gets no role, so Bedrock calls fail |
| IRSA, and the secret's role | An IAM OIDC provider for the cluster | The role can't be assumed |
| Secrets Manager | External Secrets Operator 0.16.0 or later (serves `external-secrets.io/v1`), watching the namespace | The apply script stops before anything is applied |
| Storage | The Amazon EFS CSI driver, an EFS file system with a mount target in every Availability Zone your nodes use, and a security group allowing NFS (TCP 2049) from the nodes | Shared volumes stay Pending or fail to mount |
| Storage | The Amazon EBS CSI driver | MySQL, Redis, Kafka and Qdrant volumes stay Pending |
| Web access | An ingress controller (or a load balancer), a DNS name and a certificate | Nothing answers on the host |

Outbound traffic the install needs:

| From | To |
|---|---|
| Nodes | Docker Hub (`docker.io/bitoai` and the other images in `VERSION`), unless you mirror them (section 8) |
| llm-gateway | The Bedrock runtime endpoint of the Region, and the Pod Identity Agent (`169.254.170.23`, port 80) or STS (IRSA) |
| External Secrets Operator | STS and Secrets Manager in the Region |
| integration-service and the review Jobs | Your Git server |
| `embeddings-ollama` | `registry.ollama.ai`, once, for the model download (about 275 MB) |

The package ships one NetworkPolicy, for `embeddings-ollama`: only llm-gateway
may call it. Any other egress rules are yours.

## 3. Get the package

Bito publishes the package as `bito-code-review-agent-kustomize-<VERSION>.tar.gz`
as an asset of each
[GitHub Release](https://github.com/gitbito/CodeReviewAgent-Kustomize/releases), with a
`.sha256` file and a detached GPG signature (`.asc`) next to it. Your Bito contact gives
you `<VERSION>`. Download it, check it and extract it into your Git repository:

```bash
VERSION=<VERSION>
BASE=https://github.com/gitbito/CodeReviewAgent-Kustomize/releases/download/$VERSION
curl -fLO $BASE/bito-code-review-agent-kustomize-$VERSION.tar.gz
curl -fLO $BASE/bito-code-review-agent-kustomize-$VERSION.tar.gz.sha256
sha256sum -c bito-code-review-agent-kustomize-$VERSION.tar.gz.sha256
tar -xzf bito-code-review-agent-kustomize-$VERSION.tar.gz
cd bito-code-review-agent-kustomize-$VERSION
```

On a Mac without `sha256sum`, run `shasum -a 256 -c` on the same `.sha256`
file instead.

To check the signature as well, download the `.asc` file from the same release
and run `gpg --verify bito-code-review-agent-kustomize-$VERSION.tar.gz.asc
bito-code-review-agent-kustomize-$VERSION.tar.gz` with Bito's public signing key,
which your Bito contact provides.

If the cluster's network can't reach `github.com`, download the files on
a machine that can and copy them over.

What's inside:

| Path | What it is |
|---|---|
| `kustomize/base/` | The platform, generated from Bito's Helm chart. Never edit it. The next release replaces it. |
| `kustomize/components/` | Optional pieces: `aws-pod-identity`, `aws-iam-role`, `gateway-routing`, `external-secrets` (with its own README), `self-hosted-embeddings`, `nfs-provisioner` |
| `kustomize/overlays/customer-example/` | The EKS overlay you copy and edit (section 9) |
| `kustomize/README.md` | The general Kustomize install guide (any Kubernetes) |
| `scripts/kustomize-apply.sh` | Checks and applies an overlay (section 11) |
| `scripts/gen-secrets.sh` | Writes the JSON for the Secrets Manager secret (section 5) |
| `scripts/admin-recovery.sh` | Makes an address the administrator again (section 14) |
| `kustomize/eks-deployment-guide.md` | This guide |
| `VERSION` | The package version and every image it runs |
| `CHANGES.md` | What changed since the previous release (upgrades only) |

## 4. IAM role for Bedrock

llm-gateway is the only pod that calls Bedrock, and it's the only pod that gets
this role. It runs as its own ServiceAccount, `llm-gateway`, which the IAM-role
component creates.

EKS Pod Identity (4.1) and IRSA (4.2) are two ways to give llm-gateway the same
role. Set up one of them, not both. The example overlay uses Pod Identity. For
IRSA, swap the component as section 9 shows.

**Permission policy** (the same for Pod Identity and IRSA):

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

The `global.` model ids this guide uses are cross-Region inference profiles,
which is why the foundation-model ARN has a wildcard Region. If you narrow the
resources, allow the models in `config.env` and also
`us.anthropic.claude-sonnet-4-5-20250929-v1:0`, which llm-gateway uses for some
requests.

### 4.1 EKS Pod Identity (`aws-pod-identity`)

Trust policy:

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

Then link the role to the ServiceAccount, before the first apply:

```bash
aws eks create-pod-identity-association --region <REGION> --cluster-name <CLUSTER> \
  --namespace bito --service-account llm-gateway \
  --role-arn arn:aws:iam::<ACCOUNT_ID>:role/<BEDROCK_ROLE>
```

EKS gives the credentials only to pods created after the association exists. If
you create it after the install, run
`kubectl -n bito rollout restart deployment/llm-gateway`. Nothing in the overlay
names the role.

### 4.2 IRSA (`aws-iam-role`)

Trust policy:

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

In the overlay (section 9), replace `../../components/aws-pod-identity` with
`../../components/aws-iam-role` in `kustomization.yaml`, and set the role in
`config.env`: `awsRoleArn=arn:aws:iam::<ACCOUNT_ID>:role/<BEDROCK_ROLE>`. No Pod
Identity association is needed. The component mounts the projected token
itself, so it doesn't depend on the EKS webhook.

## 5. Secrets

### 5.1 The one secret, and what ESO makes of it

Every credential lives in one Secrets Manager secret, `bito-cra/platform`, as a
JSON object of strings. The External Secrets Operator (ESO) reads it and writes
six Kubernetes Secrets, which the pods read as environment variables or files.
The pods never call Secrets Manager.

| Property | Kubernetes Secret | Value |
|---|---|---|
| `encryption-key` | `platform-secrets` | 32 random bytes, base64. Encrypts the Git tokens Bito stores. **Never change it after the first install.** |
| `webhook-secret` | `platform-secrets` | Random. Git providers sign webhooks with it. **Never change it after the first install.** |
| `bitoai-embedding-key` | `platform-secrets` | Empty unless Bito gave you one |
| `auth-token` | `platform-secrets` | Empty |
| `anthropic-api-key`, `openai-api-key`, `xai-api-key` | `llm-credentials` | Empty: Bedrock goes through the IAM role |
| `mysql-root-password` | `platform-chart-mysql-users` | Random, 32 characters. **Never change it after the first install.** |
| `replication-password`, `auth-service-password`, `adaptive-learning-password`, `quality-mgr-password`, `integration-password` | `platform-chart-mysql-users` | Random, 24 characters each |
| `admin-bootstrap-password` | `auth-admin-bootstrap` | The first admin's starting password (section 13): 12+ characters with 3 of upper, lower, digit, symbol. `gen-secrets.sh` makes a random one |
| `license-server-access-key` | `license-server-access` | Only when the license comes from your license server: the access key its admin gives you. Empty otherwise |
| `smtp-username`, `smtp-password` | `auth-credentials` | Only with an SMTP relay that needs a login. Empty otherwise |
| `smtp-ca-pem` | `auth-credentials` | Only for a relay with a private CA: its PEM. Empty otherwise |
| `sendgrid-api-key` | `auth-credentials` | Only with SendGrid (a key from Bito). Empty otherwise |

Every property must exist, even when empty. One missing property and ESO
creates none of that Secret's keys.

### 5.2 Create the secret

1. Write the JSON. `gen-secrets.sh` fills it with random values (mode 600,
   nothing printed):

   ```bash
   scripts/gen-secrets.sh --aws-secret bito-cra-platform.json
   ```

2. Fill in the values only you have, in that file:
   `license-server-access-key` (license server), `smtp-username`, `smtp-password`
   and `smtp-ca-pem` (an SMTP relay that needs them; the PEM with `\n` line
   breaks), `sendgrid-api-key` (SendGrid). Leave the others empty.
   `admin-bootstrap-password` is already a random starting password.

3. Create the secret, then delete the file:

   ```bash
   aws secretsmanager create-secret --region <REGION> --name bito-cra/platform \
     --secret-string file://bito-cra-platform.json
   rm -P bito-cra-platform.json
   ```

   That is the macOS command; on Linux run `shred -u bito-cra-platform.json`.

In the AWS console instead, choose **Other type of secret**, open the
**Plaintext** tab and paste the whole file. The Key/value tab doesn't keep empty
values reliably. Keep the default `aws/secretsmanager` key, or add `kms:Decrypt`
on yours to the role below.

Already running Bito with hand-made Secrets? `--from-cluster bito` copies the
values the install runs with today, so MySQL and the stored Git tokens keep
working. Never generate new values for a running install.

### 5.3 The IAM role ESO uses

ESO signs in as the ServiceAccount `bito-external-secrets`, which the
`external-secrets` component creates. No Bito pod runs as it.

Trust policy (IRSA):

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

Permission policy:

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

Find the issuer with
`aws eks describe-cluster --name <CLUSTER> --region <REGION> --query cluster.identity.oidc.issuer --output text`.

A cluster with no IAM OIDC provider (Pod Identity only) can't use this sign-in.
Remove the SecretStore's `auth` block instead and give the ESO controller's own
role read access to the secret. `kustomize/components/external-secrets/README.md`
has the patch. The same README shows how to use a ClusterSecretStore you already
run.

### 5.4 Without Secrets Manager

Remove `external-secrets` and its role patch from the overlay, and create
`platform-secrets` and `llm-credentials` yourself, plus the MySQL password file
and its `secretGenerator`, as `kustomize/README.md` section 3 (B) describes.
Create the auth-service Secrets too: `auth-admin-bootstrap` when `adminEmail`
is set, `license-server-access` in license-server mode, and `auth-credentials`
for an SMTP relay that needs a login or a private CA, or for SendGrid.
Never commit them. The apply script checks every key the pods need in either
case.

## 6. Storage

Seven shared volumes (review logs, cloned repositories, custom rules, review
artifacts) are mounted by several pods at once and need ReadWriteMany, so they
go on EFS. MySQL, Redis, Kafka and Qdrant (five volumes) go on gp3. Both classes
are cluster-wide and yours to create. The overlay expects these names:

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
---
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

Neither sets `reclaimPolicy`, so deleting a claim deletes its volume. Add
`reclaimPolicy: Retain` to keep them.

The class of a claim can't change once it's created. Other names? Change them in
the overlay before the first apply: `patches/storage-rwx.yaml` for `efs-sc` and
the two gp3 patches in `kustomization.yaml`. Sizes live in
`patches/storage-rwx.yaml` (shared volumes, 3 to 10 GiB each) and can grow later
if the class allows expansion.

gp3 volumes are tied to one Availability Zone. If you pin the Bito pods to a
node group (section 10), give it nodes in the zones where the volumes were
created, or the StatefulSets can't start after a reschedule.

## 7. Ingress, DNS and TLS

Bring your own ingress. CRA needs one route: `https://<HOST>/` to the Service
`web-ui`, port 80. web-ui's nginx sends every other path where it belongs:

| Path | Goes to |
|---|---|
| `/` | The browser app |
| `/integration/` | integration-service, including Git webhooks at `/integration/int/api/v1/webhook` |
| `/auth/api/` | auth-service |
| `/analytics/` | analytics |

Every other Service stays inside the cluster.

The overlay ships one Ingress, `web-ui-ingress`. Its host follows `webUiHost`
in `config.env`. You set the IngressClass and, if your controller needs them,
annotations in `patches/ingress.yaml`, which has commented examples for the AWS
Load Balancer Controller and ingress-nginx. If you route with something else (a
Gateway API route, a service mesh, a shared ALB you manage), delete the Ingress
in the overlay with a `$patch: delete` patch (`kustomize/README.md` section 4,
option B) and point your route at `web-ui:80`.

What your ingress has to do:

| Requirement | Detail |
|---|---|
| DNS | `<HOST>` resolves to your ingress or load balancer. You create the record. |
| TLS | Terminated at your ingress or load balancer, with your certificate. With a TLS Secret in the namespace, keep the `tls:` block in `patches/ingress.yaml`. With TLS on a load balancer, delete it and the matching line under `replacements:` (`kustomize/README.md` section 4). |
| Forwarded headers | Pass `X-Forwarded-Proto: https`, so links and redirects stay on HTTPS. |
| Read timeout | At least 180 seconds. On an ALB: `idle_timeout.timeout_seconds=180`. |
| Request body size | Several MB. Git providers send large push and merge request webhooks, and ingress-nginx's default of 1 MB rejects some (`nginx.ingress.kubernetes.io/proxy-body-size`). |
| Webhooks | Your Git server must reach `https://<HOST>/integration/int/api/v1/webhook`. A self-hosted Git server only needs your network. GitHub.com, GitLab.com and Bitbucket Cloud need it from the internet, and `kustomize/README.md` section 4 shows how to expose only that path. |

## 8. Images and your own registry

`VERSION` lists every image the release runs, with its tag. They come from
Docker Hub: Bito's from `docker.io/bitoai`, plus MySQL, Redis, Apache Kafka,
Qdrant, busybox and Ollama.

To pull from your own registry, copy each image and add one `images:` entry per
image to the overlay. Copy every architecture of each image (for example
`crane copy` or `skopeo copy --all`), or at least the architecture of your
nodes. The per-PR review Jobs use the image of the `cra`
Deployment, so the `go-cra` entry moves both.

```yaml
images:
  - name: docker.io/bitoai/go-cra
    newName: <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/bitoai/go-cra
  - name: mysql
    newName: <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/library/mysql
```

Nodes pull from ECR in the same account with their own role. For a registry
that needs a login, add the pull secret to the ServiceAccounts the pods run as:
`default` (every Bito service and review Job), `llm-gateway` and
`platform-chart-qdrant`.

The `self-hosted-embeddings` component runs `ollama/ollama`, which downloads its
model (about 275 MB) from `registry.ollama.ai` when it first starts.

## 9. Write the overlay

`kustomize/overlays/customer-example` is already set up for EKS: Pod Identity
for Bedrock, `gateway-routing`, secrets from Secrets Manager through ESO,
in-cluster embeddings, `efs-sc` and gp3. No secret is in it. Copy it inside the
package and edit the copy. Never edit `base/` or `components/`.

```bash
cp -r kustomize/overlays/customer-example kustomize/overlays/<SITE>
```

| File | What you set |
|---|---|
| `config.env` | Every `CHANGE_ME`: the host in four URLs, `awsRegion` and `awsBedrockRegion`, and `licenseWorkspaceId` (Bito gives it to you). The license, first administrator and email settings (section 9.1). The models are set to the ones below. IRSA only: uncomment `awsRoleArn`. |
| `onprem-config.json` | The same host, in the five URLs the browser app uses (`https://<HOST>/integration/` three times, `https://<HOST>/analytics/`, `https://<HOST>/auth/`) |
| `kustomization.yaml` | The ESO role: `arn:aws:iam::<ACCOUNT_ID>:role/<SECRETS_READER_ROLE>` in the `bito-external-secrets` patch. IRSA only: `aws-iam-role` instead of `aws-pod-identity`. |
| `patches/ingress.yaml` | Your IngressClass, its annotations, and the TLS block (section 7) |
| `patches/storage-rwx.yaml` | Nothing, unless your EFS class isn't named `efs-sc` or you want other sizes |
| `patches/node-placement.yaml`, `patches/integration-service.yaml` | Optional: dedicated node groups (section 10) |

The models in `config.env`, which the Bedrock policy must allow (section 4):

```bash
modelProvider=bedrock
modelSummary=global.anthropic.claude-haiku-5-5
modelReview=global.anthropic.claude-sonnet-5-5
modelCoordinator=global.anthropic.claude-sonnet-5-5
modelWorker=global.anthropic.claude-sonnet-5-5
modelRescue=global.anthropic.claude-haiku-5-5
modelGate=global.anthropic.claude-haiku-5-5
```

Below them, `config.env` lists optional per-feature models, all commented out:
`modelGatewayDefault`, `modelLearnedRules`, `modelAdaptiveLearning`,
`modelSecurityScan`, `modelCodeAnalysis`, `modelCustomGuidelines`,
`modelPrChecks`, `modelDedupe` and `modelFindingCleanup`. Left out, each feature
keeps its default. Uncomment one to give that feature its own model, for
example a Haiku model for duplicate finding. Any model you set must be allowed
in the Bedrock policy too. Keep comments on their own lines: in `config.env` a
`#` after a value becomes part of the value.

The Secrets Manager secret is read in `awsRegion`: a replacement in
`kustomization.yaml` copies it into the SecretStore, so there's no separate
setting for it.

The components in the shipped `kustomization.yaml`:

```yaml
components:
  - ../../components/aws-pod-identity        # IRSA: ../../components/aws-iam-role
  - ../../components/gateway-routing
  - ../../components/external-secrets
  - ../../components/self-hosted-embeddings
```

With the placeholders filled in, the overlay builds no Secret: the credentials
come from six ExternalSecrets. Don't set `namePrefix` or `nameSuffix`: the services find each other by
fixed names. Any `CHANGE_ME` left stops the apply.

Look at the result before applying anything:

```bash
kubectl kustomize kustomize/overlays/<SITE> | less
```

### 9.1 License, first administrator and email

These settings are in `config.env` too. Set them before the first apply:
auth-service keeps the workspace id from its first start and refuses a different
one later.

| Setting | Set it to | When |
|---|---|---|
| `licenseWorkspaceId` | The Bito workspace id this installation is licensed for (digits) | Always |
| `licenseEnvironment` | `production` | Always (`staging` only for Bito's own test keys) |
| `adminEmail` | The first administrator's address, one address | Recommended; needed without email |
| `adminRecovery` | Empty | Only for admin recovery (section 14) |
| `licenseServerUrl` | Your license server's base URL, for example `https://license.<YOUR_DOMAIN>`, no user name or password | License server only; empty means activated in the UI |
| `licenseServerCaFile` | `/etc/bito/license-server-ca/ca.crt` | License server behind a private CA, with the ConfigMap below |
| `licenseServerAllowHttp` | `true` (default) accepts an `http://` server URL; `false` accepts only `https://` | License server only |
| `smtpHost`, `smtpPort`, `smtpFrom` | Your relay, its port, and the sender (`Name <address>` or an address) | Email through your relay; empty `smtpHost` means no SMTP |
| `smtpFromName`, `smtpTlsMode`, `smtpTimeout` | Optional; `smtpTlsMode` is `starttls` (default), `implicit` or `none` | With SMTP |
| `sendgridFromEmail`, `sendgridFromName` | The sender address and name Bito agreed with you; add these lines | SendGrid only |

The matching secret values (license-server access key, SMTP login and CA,
SendGrid key) go in Secrets Manager (section 5.2), never in `config.env`.

License server behind a private CA: create the ConfigMap before you apply.

```bash
kubectl create namespace bito --dry-run=client -o yaml | kubectl apply -f -
kubectl -n bito create configmap license-server-ca --from-file=ca.crt=<your-ca.pem>
```

Use `https://` when the license server has a certificate the installation can
trust (a public CA, or your private CA through `licenseServerCaFile`): the
connection is then verified and encrypted. Over `http://` the access key travels
unencrypted, so keep that path inside your network.

## 10. Where to change a setting

Plain settings go in `config.env`, one `key=value` per line. A change gives the
`platform-config` ConfigMap a new name, and the services that read it restart.

| Key | Default | What it does |
|---|---|---|
| `webUiHost`, `webUiExternalUrl`, `appBaseUrl`, `integrationBaseUrl` | placeholder | Section 9 |
| `awsRegion`, `awsBedrockRegion` | placeholder | The Region of AWS calls and of the Secrets Manager secret, and the Region of Bedrock |
| `modelProvider`, `modelSummary`, `modelReview`, `modelCoordinator`, `modelWorker`, `modelRescue`, `modelGate` | section 9 | The models reviews use. Required with `gateway-routing`. |
| `modelGatewayDefault`, `modelLearnedRules`, `modelAdaptiveLearning`, `modelSecurityScan`, `modelCodeAnalysis`, `modelCustomGuidelines`, `modelPrChecks`, `modelDedupe`, `modelFindingCleanup` | empty | Optional per-feature models (section 9). Empty keeps the feature's default. |
| `awsRoleArn` | empty | The Bedrock role, IRSA only |
| `egressAllowHosts` | empty | Private hosts integration-service may reach for a self-hosted Bito AI Architect (`host` or `*.suffix`, optional `:port`, comma-separated) |
| `secretsManagerArn` | empty | Leave empty with `external-secrets`. llm-gateway then reads no secret itself. |

Secrets never go in `config.env`. Some values aren't settings at all and need a
patch in the overlay's `patches:`.

**Dedicated node groups.** The overlay ships two optional patches, listed but
commented out under `patches:` in `kustomization.yaml`. Fill in the
`CHANGE_ME` values in the file, then uncomment its entries.

| File | What it places | How |
|---|---|---|
| `patches/node-placement.yaml` | Every Deployment, StatefulSet and Job of the build (13 workloads) | A JSON patch adding a `nodeSelector` on `nodepool` and a toleration for your taint. Give the node group nodes in the zones of the gp3 volumes (section 6). |
| `patches/integration-service.yaml` | The per-PR review Jobs, which integration-service creates at run time | integration-service settings: `k8s_job.node_selector` (`key=value,key=value`) and `k8s_job.tolerations` (a JSON array) |

Keep the `k8s_job.tolerations` value in single quotes. In double quotes the
inner quotes break the YAML and the overlay stops building.

**Review Jobs: size.** In the same `patches/integration-service.yaml`:
`k8s_job.cpu.request`, `k8s_job.cpu.limit`, `k8s_job.memory.request`,
`k8s_job.memory.limit`. Defaults: requests 2 CPU and 4 GiB, limits 4 CPU and
8 GiB.

**CPU or memory of a service**: a strategic merge patch on its Deployment's
`resources`, the same shape as `patches/integration-service.yaml`.

**Volume sizes**: `patches/storage-rwx.yaml` for the shared volumes. For the
StatefulSets, patch `volumeClaimTemplates` before the first apply. Kubernetes
doesn't allow changing them afterwards.

## 11. Apply

Order of the whole install:

1. Bedrock role and its association or trust (section 4).
2. The secret and the secrets-reader role (section 5).
3. ESO, the CSI drivers and the storage classes, then DNS and the TLS certificate.
4. The overlay (section 9).
5. The apply:

```bash
scripts/kustomize-apply.sh kustomize/overlays/<SITE>
```

What the script does, in order:

1. Builds the overlay and stops if any `CHANGE_ME` placeholder is left.
2. Creates the namespace if it doesn't exist.
3. Checks that every secret key a pod needs comes from the overlay (an ExternalSecret) or already exists in the namespace. Stops before applying anything otherwise, naming the Secret and key.
4. Applies the ServiceAccount, SecretStore and ExternalSecrets, then waits up to 5 minutes for each ExternalSecret to be Ready.
5. Deletes the previous mysql-init Job (a Job can't be changed in place) and applies everything with server-side apply.
6. Waits for mysql-init and for every Deployment and StatefulSet to roll out.

`TIMEOUT=20m` raises the wait (default 15 minutes). The first start pulls large
images: go-cra is about 1.5 GB and Ollama about 4.3 GB.

The script deletes nothing except the finished mysql-init Job. It needs
permission to create Role and RoleBinding.

On the first start some services may restart a few times while MySQL comes up.
analytics has no wait for MySQL, so it crash-loops with `connection refused`
until MySQL is ready, then runs. That's expected.

## 12. Verify the install

```bash
kubectl -n bito get externalsecret
kubectl -n bito get pods
kubectl -n bito logs deploy/llm-gateway | grep -E 'bedrock credentials mode|provider registered'
curl -sS -o /dev/null -w '%{http_code}\n' https://<HOST>/
curl -sS https://<HOST>/auth/api/license/status | jq '{state, usable, reason, source, workspace_id, admin_email}'
```

There are six ExternalSecrets, each `SecretSynced` / `True`, and every pod is
`Running` `1/1`. The `mysql-init` Job and its pod are removed 5 minutes after they complete.
Right after the apply, `kubectl -n bito get job` shows it Complete.

llm-gateway logs `bedrock credentials mode` with `"source":"CredentialsEndpointProvider"`
(Pod Identity) or the role ARN (IRSA), then `provider registered` for `bedrock`.
The UI answers 200. The license status answers without signing in: `workspace_id`
is your `licenseWorkspaceId` and `admin_email` your `adminEmail`. Before the
license is activated, `usable` is `false` (section 13 activates it). From a license
server, `source` is `license-server` and `usable` turns `true` once the key is
fetched; if it doesn't, `reason` says why.

The real test is a review. Open a pull request after section 13 and watch:

```bash
kubectl -n bito get jobs -w
kubectl -n bito logs deploy/llm-gateway --since=10m | grep '"provider":"bedrock"'
```

A `cra-review-<id>` Job appears, then turns Complete.

## 13. First-run configuration

Before the first apply, set `adminEmail` in `config.env` to the person who will
administer Bito (one address). The starting password is `admin-bootstrap-password`
in Secrets Manager (section 5).

1. Open `https://<HOST>`.
2. License the installation. No sign-in is needed while it has no license.
   - Activated in the UI: the license screen shows an activation code. Send it
     to your Bito contact and paste the key they return.
   - From your license server: the license is fetched at start and there is no
     activation screen. If the fetch fails, the license screen names the problem
     in its title (for example "No free installation slot on the license server"
     or "The license server didn't accept this installation's access key"). Fix
     that on the license server, then press **Fetch license**.

   `curl -sS https://<HOST>/auth/api/license/status | jq .usable` prints `true`
   once the installation is licensed.
3. auth-service then creates `adminEmail`'s account as the administrator. Give
   that person the starting password:
   `kubectl -n bito get secret auth-admin-bootstrap -o jsonpath='{.data.password}' | base64 -d`.
   They sign in with it within 72 hours and choose their own. If nothing
   happens, `kubectl -n bito logs deploy/auth-service | grep 'first admin'` says why.
   Without `adminEmail`: with email set up, the first person to confirm an
   emailed code becomes the administrator; without email, see ONPREM-INSTALL.md §3G.
4. Connect your Git provider (GitHub Enterprise, GitLab or Bitbucket) with an access token. Bito registers the webhooks at `integrationBaseUrl`.
5. Invite your team.
6. Open a pull request: Bito posts its review as comments.

## 14. Day 2

**Change a setting.** Edit `config.env` or a patch, then run the same
`kustomize-apply.sh` command. Services that read the changed value restart.

**Rotate a secret.** Change the property in Secrets Manager. ESO picks it up
within an hour. To sync at once:

```bash
kubectl -n bito annotate externalsecret <name> force-sync="$(date +%s)" --overwrite
```

Pods read secrets when they start, so restart the ones that use the value. For
a MySQL password, run `kustomize-apply.sh` first: its mysql-init Job sets the new
password in MySQL. Restart a service before that and it can't sign in. Never
rotate `encryption-key`, `webhook-secret` or `mysql-root-password`. The full
runbook is in `kustomize/components/external-secrets/README.md`.

**Admin recovery.** When no administrator can sign in (left, forgot the
password, locked out), make an address the administrator again:

```bash
scripts/admin-recovery.sh --email <address> kustomize/overlays/<SITE>
```

It puts a new `admin-bootstrap-password` in Secrets Manager, forces the sync and
waits until the Secret holds it, sets `adminEmail` and raises `adminRecovery`
in `config.env`, applies, and waits for auth-service. The apply restarts every
service that reads `platform-config`, so expect a minute or two without the UI.
Then give that person the starting password as in section 13. The previous administrator keeps the admin
role until someone removes it. By hand, the order matters: see "Admin recovery"
in `kustomize/components/external-secrets/README.md`.

Commit the changed `config.env` (`adminEmail`, `adminRecovery`), or the next
apply from another checkout sets them back.

**Change the email settings.** Non-secret settings (`smtpHost`, `smtpFrom`,
SendGrid sender): edit `config.env` and run `kustomize-apply.sh`; auth-service
restarts. SMTP login, CA or SendGrid key: change the property in Secrets Manager
and force the sync of `auth-credentials`. auth-service reads these files on every
send, so the new value applies within a minute or two (once Kubernetes refreshes
the mounted file), without a restart.

**Change the license-server access key.** Change `license-server-access-key` in
Secrets Manager, force the sync of `license-server-access`, then restart
auth-service (it reads the key at start):
`kubectl -n bito rollout restart deploy/auth-service`.

**Renew the license.** Activated in the UI: in **Workspace Settings → License**,
an admin uses **Request renewal** (it opens an email to Bito support with the
activation code), then **Renew license** to paste the new key. From a license
server: its admin loads the renewed key there, then an admin presses **Refresh
license** in **Workspace Settings → License**. Before the end date admins see
an "expiring" notice; after it there's a grace period with a banner, then
sign-in, reviews and integrations stop until the license is renewed.

**Upgrade.** Extract the new package next to the old one and copy your overlay
directory into its `kustomize/overlays/`. Read `CHANGES.md`: when the example
overlay changed, make the same change in yours. Then run `kustomize-apply.sh`
from the new package. `kubectl apply` removes nothing: an object a release no
longer ships stays until you delete it.

**Back up** MySQL (workspaces, users, rules, review history) and Qdrant. The
package doesn't do backups.

**Uninstall.** With a license server, and when you will delete the data (the
namespace or the volumes), first free this installation's slot while
auth-service still runs, or the slot stays counted:

```bash
kubectl -n bito exec deploy/auth-service -- /opt/bito/auth-service/auth-service license release
```

It prints `"released":true`. If the installation is already gone, the license
server's admin frees the slot with `license-server release <install id> --reason <text>`.
Keeping the data keeps the slot. Then `kubectl delete -k kustomize/overlays/<SITE>`. The volumes go
with their claims unless the classes keep them (section 6). The Secrets stay,
because the ExternalSecrets use `deletionPolicy: Retain`.

## 15. Troubleshooting

| Symptom | Likely cause | Look at |
|---|---|---|
| Apply stops: `CHANGE_ME placeholders left` | A placeholder in `config.env`, `onprem-config.json`, `patches/ingress.yaml`, or the ESO role ARN in `kustomization.yaml` | The lines the script prints |
| Apply stops: `key ... of Secret ...: not provided by the overlay` | `external-secrets` without `aws-pod-identity` or `aws-iam-role` (AWS keys), or a component missing | Section 1 |
| Apply stops: `External Secrets Operator is not installed` | ESO missing, or older than 0.16 | `kubectl get crd externalsecrets.external-secrets.io` |
| ExternalSecret not Ready, `secret does not exist at provider` | Wrong secret name or Region | `kubectl -n bito describe externalsecret <name>` |
| ExternalSecret not Ready, access denied | Role ARN in the patch, trust policy subject (`system:serviceaccount:bito:bito-external-secrets`), audience, or the permission policy | The same, and the ESO controller log |
| One Secret missing keys | A property missing from the JSON | Section 5.1 |
| Pods in `CreateContainerConfigError` | A Secret or key missing | `kubectl -n bito describe pod <pod>` |
| Pods crash with `exec format error` | The image has no build for the node's architecture, usually because a copy in your own registry kept only one architecture | Section 8: copy every architecture of each image |
| Claims Pending | Storage class missing or misnamed, CSI driver missing | `kubectl -n bito describe pvc <claim>` |
| Pods in `ContainerCreating` with a mount error | No EFS mount target in the node's zone, or port 2049 blocked | `kubectl -n bito describe pod <pod>` |
| StatefulSet pod Pending after a node change, volume node affinity conflict | Its gp3 volume is in another Availability Zone | Section 6 |
| Bedrock calls fail with access denied | Pod Identity association missing, wrong trust policy, a model or inference profile not in the permission policy | llm-gateway log |
| llm-gateway logs no `bedrock` provider | No credentials at start-up: association created after the pod | Restart llm-gateway (section 4.1) |
| Review Job stays Pending | Node selector or tolerations match no node | `kubectl -n bito describe pod -l job-name=cra-review-<id>` |
| Overlay stops building after adding review settings | Double-quoted `k8s_job.tolerations` | Section 10 |
| Embedding calls fail with 502 | `embeddings-ollama` not running, or it couldn't download the model | `kubectl -n bito logs deploy/embeddings-ollama` |
| Webhooks never arrive | The Git server can't reach `integrationBaseUrl`, or the ingress rejects the body size | Ingress controller log |
| Redirects to `http://` | TLS ends at a load balancer and `X-Forwarded-Proto` isn't passed | Section 7 |
| Apply stops: `adminRecovery` refused | Not empty and not a whole number from 1 to 999999 | `config.env` |
| License key refused, or `workspace_id` in the license status isn't your `licenseWorkspaceId` | The key is for another workspace, or `licenseWorkspaceId` was changed after the first start (the installation keeps the first one) | `curl https://<HOST>/auth/api/license/status`; `kubectl -n bito logs deploy/auth-service \| grep 'refusing workspace id'` |
| License screen: "No free installation slot on the license server", "The license server didn't accept this installation's access key", "Bito can't reach the license server" or "The license server has no license for this workspace" | Slot limit reached, access key not accepted, server unreachable, or another workspace id | The steps on the screen and the `reason` in the license status, then **Fetch license** |
| License server unreachable over `https://` with a certificate error | Private CA not trusted | `licenseServerCaFile` and the `license-server-ca` ConfigMap (section 9.1) |
| No administrator after licensing | `adminEmail` empty, or `admin-bootstrap-password` empty or too weak | `kubectl -n bito logs deploy/auth-service \| grep 'first admin'` |
| No sign-in emails | `smtpHost` empty, the relay refuses the login or TLS mode, or `auth-credentials` is missing a key | `kubectl -n bito logs deploy/auth-service \| grep 'email not sent'` |
| License reads as invalid after a node clock change | Clock set back by more than two days | Keep node clocks on NTP |

## 16. Tested configuration

| Area | Tested with |
|---|---|
| Cluster | Amazon EKS, Kubernetes 1.35, amd64 nodes |
| Bedrock | EKS Pod Identity on llm-gateway, `global.anthropic.claude-sonnet-5-5` and `global.anthropic.claude-haiku-5-5` |
| Secrets | AWS Secrets Manager through External Secrets Operator 1.1.0, IRSA role for ESO |
| Storage | EFS (`efs-sc`, access points) and gp3 |
| Ingress | AWS Load Balancer Controller (ALB), HTTPS |
| Nodes | Bito workloads on one dedicated node group, review Jobs on another (section 10) |
| Embeddings | In-cluster Ollama (`self-hosted-embeddings`) |
| End to end | Pull request reviews with every comment posted |

## 17. Known limitations

| Item | Detail |
|---|---|
| CPU architecture | Tested on amd64 nodes only. The images are published for arm64 (Graviton) too, but arm64 nodes have not been tested (section 2.2). |
| Pod Security | The pods meet `baseline`, not `restricted`. |
| Embeddings model | `embeddings-ollama` downloads its model from `registry.ollama.ai` on first start (section 2.2). |

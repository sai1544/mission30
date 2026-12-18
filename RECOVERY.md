# Mission 30 — Laptop Recovery Guide

Checkpoint: 18 December 2026

## 1. Project objective
Build an enterprise DevSecOps lab around the AWS Retail Store Sample App using AWS EC2, K3s, Harness CI/CD, GitHub and Argo CD. Argo CD is installed as a foundation; do not assume full GitOps automation is completed.

## 2. Git backup checkpoint

| Repository | Verified checkpoint from old laptop |
|---|---|
| sai1544/mission30 | f70e9f6 |
| sai1544/retail-enterprise-devops | 74fb645 |
| sai1544/retail-store-sample-app | d7a380b |

All three working trees were clean at backup. The parent repository has five unresolved Gitleaks findings. Do not push further changes until reviewed. Rotate any real exposed credentials and remove them from history; coordinate history rewriting before force-pushing.

## 3. Before retiring the old laptop

- Keep access to GitHub, AWS and Harness, including MFA recovery methods.
- Securely transfer `~/.ssh/mission30-key` and its public key, `~/.kube/config`, and `local-runtime/.env` if needed. Use encrypted storage, not Git or email. Prefer provisioning fresh SSH and AWS credentials where practical.
- Preserve `~/.aws/config` or recreate it. Do not commit AWS credentials. Reissue or securely transfer credentials only if authorized.
- The original `delegates/mission30-aws-delegate.yaml` is excluded from Git; retain it securely if necessary or regenerate it through Harness.
- Verify new laptop access before wiping the old laptop.

Review the five findings locally using:

```bash
docker run --rm -v "$(pwd):/repo:ro" ghcr.io/gitleaks/gitleaks:latest git /repo --redact=100 --no-banner --verbose
```

Review rule IDs, paths and line numbers. A scan is not proof that all secrets are absent.

## 4. New laptop tools

Install Git, VS Code, AWS CLI v2, kubectl, Helm, Terraform, Python 3, Docker and OpenSSH. On Windows use WSL2; on macOS use native terminal and architecture-compatible packages. Verify versions:

```bash
git --version
aws --version
kubectl version --client
helm version --short
terraform version
python3 --version
docker --version
ssh -V
```

## 5. Restore workspace

Authenticate to GitHub with a supported credential manager or SSH. Clone into the same nested layout:

```bash
mkdir -p ~/projects
cd ~/projects
git clone https://github.com/sai1544/mission30.git
cd mission30
git clone https://github.com/sai1544/retail-enterprise-devops.git
git clone https://github.com/sai1544/retail-store-sample-app.git
```

Verify `git status` and `git log -1 --oneline` in each repository. New commits may supersede the checkpoint hashes.

## 6. Restore AWS access

The previous profile was `mission30-devops`. The working region was `ap-southeast-2`; verify this is the EC2 region. Configure authorized credentials (prefer temporary credentials if available).

```bash
aws configure --profile mission30-devops
aws sts get-caller-identity --profile mission30-devops
aws ec2 describe-instances --profile mission30-devops --region ap-southeast-2 --query 'Reservations[].Instances[].{Name:Tags[?Key==`Name`]|[0].Value,ID:InstanceId,State:State.Name,PublicIP:PublicIpAddress}' --output table
```

The EC2 instance was intentionally stopped. Identify the correct instance, start it through the AWS console or use `aws ec2 start-instances --instance-ids INSTANCE_ID --profile mission30-devops --region ap-southeast-2`. Running EC2 incurs charges. Wait for status checks and retrieve its current public IP. A non-elastic public IP may change.

## 7. Restore SSH and Kubernetes

Restore the SSH key and kubeconfig securely to their original paths. Set permissions:

```bash
chmod 700 ~/.ssh ~/.kube
chmod 600 ~/.ssh/mission30-key ~/.kube/config
kubectl config get-contexts
kubectl config use-context mission30-aws
```

The existing kubeconfig points to `https://127.0.0.1:16443`. AWS authentication alone does not establish Kubernetes connectivity. Confirm SSH username (Ubuntu is assumed below), current IP and security group access. Do not open the Kubernetes API to the internet.

```bash
ssh -i ~/.ssh/mission30-key ubuntu@EC2_PUBLIC_IP
```

On EC2, verify `sudo systemctl status k3s` and `sudo k3s kubectl get nodes`. From the new laptop, open a separate terminal and keep the tunnel running:

```bash
ssh -i ~/.ssh/mission30-key -N -o ExitOnForwardFailure=yes -L 127.0.0.1:16443:127.0.0.1:6443 ubuntu@EC2_PUBLIC_IP
```

In another terminal:

```bash
kubectl get nodes
kubectl get pods -n harness-delegate-ng
kubectl get pods -n argocd
kubectl get pods -n retail
kubectl get namespace ci-builds
```

If the kubeconfig is unavailable, regenerate it securely from the existing K3s server and set the server URL to the tunnel endpoint. Treat it as a privileged credential. Do not disable TLS verification. Check SSH host fingerprints against a trusted source if prompted.

## 8. Harness recovery

Log in to https://app.harness.io/ with the same account.

- Organization: Mission30 (`mission30`)
- Project: RetailStore (`retailstore`)
- GitHub connector: `Retail_GitHub`
- Kubernetes connector: `Mission30_AWS_Kubernetes`
- Delegate: `mission30-delegate`
- Delegate namespace: `harness-delegate-ng`
- CI runtime namespace: `ci-builds`
- CI runtime: Kubernetes, Linux, AMD64

Confirm the delegate is connected after EC2 starts, test connectors and inspect existing pipelines, templates and input sets. SaaS export is optional for this migration; account access and existing resources must be retained. Do not recreate working resources unnecessarily.

## 9. Resume project

Previous work includes local retail application validation, migration to EC2 K3s, Argo CD installation, Harness delegate and connector setup, Catalog CI build/test configuration, HTTP preflight checks and least-privilege reader RBAC. The RBAC Role and RoleBinding are backed up in `retail-enterprise-devops/kubernetes/day2-reader-rbac.yaml`; verify the referenced `day2-reader` ServiceAccount exists before using it.

Review `docs/preparation-day-2.md`, `docs/prep-day-3.md` and the DevOps repository README. Inspect the actual Harness pipeline and latest execution before choosing the next unfinished task. Exact latest pipeline execution status has not been verified.

## 10. Final acceptance checklist

- [ ] Five Gitleaks findings reviewed and real secrets remediated.
- [ ] GitHub repositories cloned and verified.
- [ ] AWS identity and EC2 access verified.
- [ ] SSH tunnel and Kubernetes nodes reachable.
- [ ] Harness delegate online and connectors tested.
- [ ] Argo CD and retail workloads healthy.
- [ ] Local environment restored if needed.
- [ ] Next unfinished pipeline task identified.
- [ ] Old laptop retired only after successful validation.

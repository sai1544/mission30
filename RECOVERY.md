# Mission 30 — Laptop recovery guide
Checkpoint: 18 December 2026

## Backup status
Three repositories were pushed to GitHub. The encrypted USB archive was checksum-verified and successfully decrypted for listing. Full restoration on a new laptop has not yet been tested. EC2 was intentionally stopped. Do not assume remote resources still exist without checking.

## 1. Install tools
Install Git, GnuPG, AWS CLI v2, kubectl, Helm, Terraform, VS Code, Python and Docker as needed. Use native macOS tools or Windows WSL2 depending on the new laptop. Confirm architecture before installing binaries.

## 2. Clone repositories
```bash
mkdir -p ~/projects
cd ~/projects
git clone https://github.com/sai1544/mission30.git
cd mission30
git clone https://github.com/sai1544/retail-enterprise-devops.git
git clone https://github.com/sai1544/retail-store-sample-app.git
```
Expected checkpoint commits: parent f70e9f6 (before security remediation), DevOps 74fb645, app d7a380b. Later commits may supersede these. Parent upstream is aws-containers/retail-store-sample-app; push personal changes to origin only.

## 3. Restore credentials
USB file: Mission30-Backup/mission30-credentials.tar.gz.gpg
Expected SHA-256: d8cb4e686852a3850850a790dea91630783c5949b22d05abb3ed7872310c1e86
Use sha256sum on Linux or shasum -a 256 on macOS. Keep password separately. Never upload archive or password to GitHub or chat.
From a Bash shell, substitute the actual archive path:
```bash
umask 077
set -o pipefail
ARCHIVE='/path/to/mission30-credentials.tar.gz.gpg'
RESTORE=$(mktemp -d)
gpg --decrypt "$ARCHIVE" | tar -xz -C "$RESTORE"
```
Proceed only if decryption/extraction succeeds. If pinentry fails, use GPG loopback with a securely entered passphrase. Inspect filenames only. Restore .ssh/mission30-key, .ssh/mission30-key.pub, .ssh/known_hosts, .aws/config, .aws/credentials and .kube/config to their respective home directories. Merge existing config/known_hosts files rather than overwriting them. Restore local-runtime/.env to ~/projects/mission30/local-runtime/.env. Set directory permissions to 700 and private files to 600 on a native Linux/macOS filesystem. Remove the temporary staging directory after verifying restoration.

## 4. AWS and remote Kubernetes
```bash
aws sts get-caller-identity --profile mission30-devops
aws ec2 describe-instances --profile mission30-devops --region ap-southeast-2 --query 'Reservations[].Instances[].[InstanceId,State.Name,PublicIpAddress,Tags]' --output table
```
Confirm region and correct EC2 instance before starting it. Starting EC2 can incur charges. Retrieve current public IP after start. Existing k3s context: mission30-aws. Kubeconfig uses localhost:16443, requiring SSH tunnel. Assuming Ubuntu user and remote API port 6443:
```bash
ssh -i ~/.ssh/mission30-key -N -o ExitOnForwardFailure=yes -L 127.0.0.1:16443:127.0.0.1:6443 ubuntu@<EC2-PUBLIC-IP>
```
Keep tunnel open. Verify SSH host identity. In a second terminal:
```bash
kubectl --context mission30-aws get nodes
kubectl --context mission30-aws get pods -A
kubectl --context mission30-aws -n argocd get pods
kubectl --context mission30-aws -n harness-delegate-ng get pods
```
Remote stack: EC2/k3s, Argo CD, Harness delegate, retail workloads. Verify actual state before changing anything.

## 5. Harness
Sign in to the same account at https://app.harness.io/ and verify organization Mission30 (mission30), project RetailStore (retailstore). GitHub connector Retail_GitHub; Kubernetes connector Mission30_AWS_Kubernetes; CI namespace ci-builds; Linux AMD64. Delegate mission30-delegate in harness-delegate-ng. Verify delegate connectivity, pipeline configuration and permissions. No independent Harness export was made. The excluded delegate manifest can be regenerated if needed; do not commit its token.

## 6. Learning checkpoint
Local retail app and remote lab established; Argo CD foundation installed; Harness CI catalog Go build work in progress. HTTP preflight positive/negative/recovery tests and least-privilege reader RBAC testing performed. RBAC manifest kubernetes/day2-reader-rbac.yaml includes Role and RoleBinding; ensure day2-reader ServiceAccount exists in harness-delegate-ng. Review docs and pipeline state before resuming.

## 7. Pending before old laptop reset
- Investigate five Gitleaks findings in manifests/retail-store.yaml (database Secret and catalog/orders passwords, including decoded duplicates). Determine whether public sample defaults or real credentials. Rotate real exposed credentials and remediate Git history as appropriate. Do not share values. Verify repository visibility.
- Verify other local-only files, Arduino sketches, personal documents, WSL projects and any infrastructure state not covered by the archive. Do not copy plaintext secrets to USB.
- Confirm account access and MFA recovery; retain a second independent encrypted backup and password separately.
- Full new-laptop restoration is untested. USB alone is a single point of failure. Do not reset until satisfied that all important files are recoverable.

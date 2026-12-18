# Retail Enterprise DevOps — Mission 30

> Hands-on enterprise DevOps learning project | AWS · Kubernetes · Harness · Argo CD

## 1. Project overview

This project demonstrates the migration of a sample microservices application from a local development environment to an AWS-hosted Kubernetes cluster, followed by integration with Harness and validation through a reusable pipeline. It is a learning environment, not a production-ready platform.

The application is the upstream [AWS Retail Store Sample App](https://github.com/aws-containers/retail-store-sample-app). Application code belongs to its upstream authors; this repository documents my infrastructure, delivery automation, troubleshooting and operational learning contributions.

- Application fork: https://github.com/sai1544/retail-store-sample-app
- DevOps repository: https://github.com/sai1544/retail-enterprise-devops
- Preserve the upstream license and attribution in the application fork.

## 2. Objectives

- Run and understand a multi-service application locally.
- Provision AWS compute and configure remote Kubernetes access.
- Move resource-intensive workloads off an 8 GB laptop.
- Deploy a Harness Delegate and configure reusable connectors.
- Install Argo CD as a foundation for GitOps.
- Execute Kubernetes-native connectivity validation using Harness.
- Parameterize the pipeline and demonstrate success, failure and recovery without changing application resources.
- Document operational incidents and repeatable recovery procedures.

## 3. Architecture

```mermaid
flowchart TD
  W[Windows laptop / WSL] -->|SSH tunnel| E[AWS EC2 Ubuntu / K3s]
  G[GitHub application fork] -. Configured connector .-> H[Harness SaaS]
  H <-->|Outbound delegate connection| D[Harness Delegate]
  subgraph E[AWS EC2 / K3s single node]
    D -->|Kubernetes API| B[Temporary execution pod: harness-build]
    B -->|Service DNS / HTTP| U[Retail UI service]
    U --> P[Retail application pods]
    A[Argo CD]
  end
  R[Docker Hub / Harness image registry] -->|Image pulls| B
```

GitHub connectivity and Argo CD installation are configured foundations. This preflight pipeline does not clone source code, build application images, or deploy via Argo CD. Full CI/CD and GitOps reconciliation of the Retail Store are future work.

## 4. Technology stack

| Component | Technology / purpose |
|---|---|
| Workstation | Windows, WSL2, VS Code, Docker Desktop |
| Source control | Git, GitHub |
| Cloud | AWS EC2, Sydney (`ap-southeast-2`) |
| Local Kubernetes | kind (initial experiment) |
| Remote Kubernetes | Single-node K3s on Ubuntu EC2 |
| Delivery orchestration | Harness SaaS |
| Execution agent | Harness Kubernetes Delegate |
| GitOps | Argo CD |
| Validation | curl, POSIX sh |
| Image sources | Docker Hub, Harness public registry, upstream application images |
| Additional learning | Terraform, Helm, Vault; not all integrated into this pipeline |

## 5. Repository and workstation preparation

Fork the upstream application and maintain a separate repository for DevOps work. This separation keeps upstream code distinct from infrastructure and operational documentation.

```bash
git clone https://github.com/sai1544/retail-store-sample-app.git
git clone https://github.com/sai1544/retail-enterprise-devops.git
cd retail-enterprise-devops
mkdir -p argocd docs harness helm kubernetes observability scripts security terraform troubleshooting vault
```

Git does not track empty directories. Add `.gitkeep` files only where empty placeholders are useful. The directories describe intended workstreams, not proof that every integration is implemented.

Check tools:

```bash
git --version
docker version
docker compose version
aws --version
kubectl version --client
helm version
terraform version
```

Docker Desktop WSL integration was enabled. WSL memory was increased to approximately 5 GB with 4 GB swap during local experimentation. This did not eliminate CPU and memory contention when running the full platform locally.

## 6. Initial local application deployment

The upstream application was initially run using Docker Compose. Its services included UI, catalog, carts, checkout and orders, plus RabbitMQ, DynamoDB Local, MariaDB, PostgreSQL, Redis and OpenSearch. Upstream application images observed during this phase used version `1.6.3`.

From the directory containing the selected Compose file:

```bash
docker compose up -d
docker compose ps
docker compose logs --tail=100 opensearch
curl -i http://localhost:8888
```

Eleven containers eventually ran; ten reported healthy and RabbitMQ had no configured health check. OpenSearch required additional startup time. The browser UI and curl response can differ; a successful HTTP request alone does not validate all application functionality.

A local kind cluster named `mission30` was also created. Retail workloads were deployed in namespace `retail`. A local UI HTTP 500 and resource contention were encountered (see troubleshooting).

## 7. Lab 1 — AWS infrastructure provisioning

AWS CLI authentication used the named profile `mission30-devops`. The account was subject to AWS Organizations service control policies (SCPs). EC2 operations in Mumbai were explicitly denied, while Sydney permitted the tested operations. IAM administrator access does not override an SCP deny.

```bash
export AWS_PROFILE=mission30-devops
export AWS_DEFAULT_REGION=ap-southeast-2
export AWS_PAGER=""
aws sts get-caller-identity
aws ec2 describe-vpcs --query 'Vpcs[*].[VpcId,CidrBlock]' --output table
```

Provisioned lab infrastructure:

- Ubuntu EC2 instance named `mission30-k8s-server`, observed instance type `t3.xlarge`.
- Existing default VPC and subnet in Sydney.
- Security group `mission30-k8s-sg` allowing SSH TCP 22 from the current trusted public IP `/32`.
- SSH key stored locally, never committed to Git.
- No public Kubernetes API port required; access uses an SSH tunnel.

The instance is manually provisioned for this lab. Terraform-managed infrastructure is a planned enhancement. Instance IDs, public IPs and private key contents are intentionally omitted from this public README.

## 8. Lab 2 — Remote Kubernetes configuration

K3s was installed on the EC2 host. The single control-plane node became Ready. This is suitable for learning but is not highly available.

On the remote host, verify:

```bash
sudo systemctl status k3s --no-pager
sudo k3s kubectl get nodes
sudo k3s kubectl get pods -A
```

For a new disposable lab host, the standard K3s installer is available at https://get.k3s.io; review the installer and pin an appropriate version before using it. Do not reinstall an existing working cluster.

A separate local kubeconfig was created from the remote K3s configuration, with the API endpoint changed to `https://127.0.0.1:16443`. Keep the CA and client credentials intact and protect the file with mode 600.

### Reconnect from WSL

```bash
export AWS_PROFILE=mission30-devops
export AWS_DEFAULT_REGION=ap-southeast-2
export AWS_PAGER=""
INSTANCE_ID='<your-instance-id>'
PUBLIC_IP=$(aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
chmod 600 ~/.ssh/mission30-key ~/.kube/mission30-aws.yaml
ssh -fN -o ExitOnForwardFailure=yes -o ConnectTimeout=10 \
  -o ServerAliveInterval=60 -o ServerAliveCountMax=3 \
  -i ~/.ssh/mission30-key \
  -L 127.0.0.1:16443:127.0.0.1:6443 ubuntu@"$PUBLIC_IP"
export KUBECONFIG="$HOME/.kube/mission30-aws.yaml"
kubectl --request-timeout=15s get nodes
```

Start a stopped instance and wait for EC2 status checks before connecting. If the local port is already bound, inspect the existing tunnel instead of blindly starting another. The personal `mission30-connect` helper automates parts of this workflow; its exact source is not reproduced here.

## 9. Lab 3 — Retail Store migration

The existing application manifests were applied to the remote cluster in namespace `retail`. The migration moved application execution from the laptop to EC2. This was a workload redeployment, not a verified persistent-data migration.

```bash
kubectl config current-context
kubectl get nodes
kubectl get deployments,pods,svc -n retail
kubectl wait --for=condition=Available deployment --all -n retail --timeout=300s
```

Observed deployments: `carts`, `carts-dynamodb`, `catalog`, `checkout`, `checkout-redis`, `orders`, `ui`. Ten retail pods were subsequently observed Running and Ready. Some had initial restarts.

For local browser access through the remote API tunnel:

```bash
kubectl port-forward -n retail svc/ui 8888:80
```

Open http://localhost:8888 while the port-forward runs. A pending external IP on a LoadBalancer service does not prevent in-cluster access via ClusterIP and DNS.

## 10. Lab 4 — Harness Delegate

The Harness Delegate was initially attempted locally, then deployed successfully on EC2 K3s in namespace `harness-delegate-ng`. The persistent delegate connects to Harness and performs supported operations on its behalf. It is distinct from temporary pipeline execution pods.

Generate the delegate manifest from the correct Harness account/project and apply it to the intended cluster. Do not commit the generated manifest if it contains tokens or Kubernetes Secret data.

```bash
kubectl get pods -n harness-delegate-ng
kubectl get deployments -n harness-delegate-ng
kubectl logs -n harness-delegate-ng deployment/mission30-delegate --tail=100
kubectl get jobs,cronjobs -n harness-delegate-ng
```

Expected: delegate Running and Ready, connected in Harness UI. Upgrader job pods in Completed state are normal successful job terminations; this alone does not prove an upgrade occurred.

The generated lab configuration included broad RBAC. Production implementations should use a dedicated service account and least-privilege permissions appropriate to the execution tasks. Do not grant cluster-admin merely to bypass an unexplained authorization error.

## 11. Labs 5–6 — Connectors

| Connector | Purpose | Status |
|---|---|---|
| Mission30 AWS Kubernetes (`Mission30_AWS_Kubernetes`) | Access the remote Kubernetes runtime | Used successfully |
| GitHub | Connect to the application fork | Created; not exercised by preflight |
| Docker Hub (`Docker_Hub`) | Pull public curl step image | Used successfully |

Connectors must be visible to the pipeline's project. The working pipeline was created in the Retail project after a connector visibility problem in `default_project`. Do not assume connector names or IDs are identical in another account.

The Docker Hub connector used anonymous access for a public image. This can be subject to rate limits. For enterprise use, prefer approved registries and scoped credentials.

## 12. Lab 7 — Argo CD

Argo CD was installed on the remote cluster, and the user reported connecting it to Harness. Seven Argo CD pods were observed Ready. This establishes the GitOps platform, but no completed Retail Store GitOps deployment is claimed.

```bash
kubectl get pods -n argocd
kubectl get svc -n argocd
kubectl port-forward -n argocd svc/argocd-server 8080:443
```

Use the authorized Argo CD login and keep credentials private. Future work: declarative Application manifests, sync policies, drift detection and rollback exercises.

## 13. Lab 8 — Safe laptop cleanup

The local Docker Compose workload was stopped and old containers' automatic restart policies were disabled. The local kind cluster was identified as a major resource consumer. Cleanup was reported complete; a fresh final inventory has not been independently inspected.

```bash
docker ps
docker stats --no-stream
docker compose ps
free -h
```

If the old local kind node is still running and no longer needed, verify the exact container before stopping it:

```bash
docker stop -t 60 mission30-control-plane
docker update --restart=no mission30-control-plane
```

These commands target the local Docker container only. Never use an unscoped `kubectl delete` or scale operation while the remote kubeconfig is active. Avoid destructive Docker volume pruning if data is needed. Confirm the remote cluster remains accessible after local cleanup.

## 14. Lab 9 — Retail Preflight Validation pipeline

### Purpose

Validate that a temporary Harness execution pod can resolve and reach the Retail UI service inside Kubernetes before adding deployment automation.

| Setting | Working value |
|---|---|
| Pipeline | Retail Preflight Validation |
| Stage | Preflight Validation |
| Step | Validate Retail Connectivity |
| Runtime | Kubernetes |
| Execution namespace | `harness-build` |
| Kubernetes connector | `Mission30_AWS_Kubernetes` |
| Image connector | `Docker_Hub` |
| Step image | `curlimages/curl:8.12.1` |
| Shell | sh |
| Source clone | Not required for this validation |

Original successful script:

```sh
curl -fsS --connect-timeout 10 --max-time 20 -o /dev/null -w 'HTTP Status: %{http_code}\n' http://ui.retail.svc.cluster.local:80
```

Expected and observed result: `HTTP Status: 200`.

### Execution lifecycle

1. Harness orchestrates the run and resolves configuration.
2. Kubernetes access is established through the configured connector and delegate.
3. A temporary execution pod is created in `harness-build`.
4. Kubernetes schedules it on the K3s node and starts Harness addon, lite-engine and curl step containers.
5. The curl step resolves the service DNS name through cluster DNS and sends an HTTP request.
6. The service routes traffic to an available backend endpoint.
7. Harness records the step result and normally cleans up execution resources.

A pod reaching Running confirms initialization, not successful application validation. Inspect the actual step logs.

## 15. Lab 10 — Runtime inputs, failure simulation and recovery

The original hardcoded URL was replaced with a dynamic URL. Four String stage inputs were created with defaults, then mapped to environment variables using the newer Harness editor's expression syntax.

| Input / environment variable | Default | Expression |
|---|---|---|
| NAMESPACE | retail | `${{ inputs.NAMESPACE }}` |
| SERVICE_NAME | ui | `${{ inputs.SERVICE_NAME }}` |
| SERVICE_PORT | 80 | `${{ inputs.SERVICE_PORT }}` |
| HEALTH_PATH | / | `${{ inputs.HEALTH_PATH }}` |

### Final working script

```sh
curl -fsS --connect-timeout 10 --max-time 20 -o /dev/null -w 'HTTP Status: %{http_code}\n' "http://${SERVICE_NAME}.${NAMESPACE}.svc.cluster.local:${SERVICE_PORT}${HEALTH_PATH}"
```

The script is deliberately kept on one line because earlier multiline shell execution encountered formatting errors. Harness supplied `set -e` in the observed execution.

- `-f`: fail on HTTP errors of 400 or greater (not a strict 2xx-only check).
- `-sS`: suppress progress output while displaying errors.
- `--connect-timeout 10`: limit connection establishment time.
- `--max-time 20`: limit total request duration.
- `-o /dev/null`: discard response body.
- `-w`: print HTTP status.

### Test evidence

| Test | Service input | Result | Assessment |
|---|---|---|---|
| Positive | ui | HTTP 200 | Passed |
| Negative | ui-invalid | curl exit 6, HTTP 000 | Expected failure observed |
| Recovery | ui | Working again, user confirmed | Passed by user report |

Negative execution log:

```text
Executing the following command(s):
set -e
curl -fsS --connect-timeout 10 --max-time 20 -o /dev/null -w 'HTTP Status: %{http_code}\n' "http://${SERVICE_NAME}.${NAMESPACE}.svc.cluster.local:${SERVICE_PORT}${HEALTH_PATH}"
curl: (6) Could not resolve host: ui-invalid.retail.svc.cluster.local
HTTP Status: 000
```

HTTP 000 is curl's indication that no HTTP response was received, not an HTTP server status. Exit code 6 indicates hostname resolution failure. The test changes only the pipeline input and does not modify Kubernetes services.

### Saved input sets

Recommended saved configuration: `Retail_UI_Validation` with `retail`, `ui`, `80`, `/`. A second configuration can use `ui-invalid` for negative testing. The user confirmed failure and recovery executions, but whether a saved input set was actually created and selected was not explicitly confirmed. Verify this in the Harness UI before marking the saved-input-set requirement complete.

The actual exported pipeline YAML has not been supplied. This README documents the working settings and script rather than presenting a guessed full YAML schema. Export the real YAML from Harness if a version-controlled pipeline definition is required.

## 16. Troubleshooting knowledge base

### Incident 1 — Git push rejected / missing directories

**Symptoms:** Push rejected because remote history differed; empty folders did not appear on GitHub.

**Resolution:** Integrate remote history using an appropriate merge or rebase, resolve conflicts, then push. Empty directories need tracked files such as `.gitkeep`.

```bash
git status
git fetch origin
git log --oneline --graph --all -15
```

Avoid force-pushing shared branches without explicit approval.

### Incident 2 — OpenSearch unhealthy during Compose startup

**Symptoms:** OpenSearch initially unhealthy; dependent startup delayed.

**Resolution:** Inspect logs and allow initialization to finish. In this lab it recovered after approximately three minutes and twenty seconds. The exact internal cause was not proven.

```bash
docker compose ps
docker compose logs --tail=100 opensearch
docker stats --no-stream
```

### Incident 3 — Local Kubernetes UI HTTP 500

**Symptoms:** UI returned HTTP 500; application logs showed a connection failure to the carts service. Carts had previously experienced a DynamoDB startup connection failure.

**Diagnosis:** Inspect service endpoints, pod readiness, dependency logs and in-cluster connectivity. A root endpoint returning 404 does not necessarily mean the service is unhealthy.

```bash
kubectl -n retail get pods,svc,endpointslices
kubectl -n retail logs deployment/ui --tail=100
kubectl -n retail logs deployment/carts --tail=100
```

**Outcome:** Remote redeployment later became Ready and UI preflight returned 200. The precise root cause and final local recovery were not independently established.

### Incident 4 — Delegate Pending / insufficient resources

**Symptoms:** Delegate could not schedule on the local kind cluster; memory requests exceeded available capacity.

**Diagnosis:** Inspect scheduler events and resource requests.

```bash
kubectl -n harness-delegate-ng get pods
kubectl -n harness-delegate-ng describe pod <delegate-pod>
kubectl describe node <node-name>
```

**Resolution:** Increased WSL memory and reduced competing workloads. Ultimately migrated to EC2, where the delegate ran successfully. Resource requests affect scheduling; limits constrain runtime consumption.

### Incident 5 — Delegate startup and health probe failures

**Symptoms:** Health endpoint returned HTTP 500 or connection refused; registration/heartbeat issues and probe failures occurred.

**Actions:** Inspected logs and probe events, reduced local contention, and temporarily increased the startup probe budget. Later logs showed registration, WebSocket connection and HTTP 200 health responses. The precise contribution of each change was not proven. Do not weaken liveness probes indiscriminately in production.

```bash
kubectl -n harness-delegate-ng describe pod <delegate-pod>
kubectl -n harness-delegate-ng logs <delegate-pod> --previous
```

### Incident 6 — Local Kubernetes API TLS handshake timeout

**Symptoms:** kubectl timed out after laptop restart; etcd reported slow reads and the API server was unstable.

**Evidence:** High CPU contention, old ShopStream and Minikube workloads, and resource-heavy Argo CD/Delegate workloads. An exit 137 was observed but OOM was not conclusively established.

**Resolution:** Stop unused local workloads, disable unwanted restart policies, and perform a controlled restart of the local kind node. Readiness recovered after retries. Long-term mitigation: move the stack to remote EC2.

```bash
docker stats --no-stream
docker logs --tail=100 mission30-control-plane
# Only when intentionally recovering the LOCAL kind cluster:
docker restart -t 60 mission30-control-plane
kubectl --context kind-mission30 --request-timeout=5s get --raw='/readyz'
```

### Incident 7 — AWS authorization denied in Mumbai

**Symptoms:** EC2 operations denied despite administrator permissions.

**Cause:** Explicit AWS Organizations SCP deny.

**Resolution:** Use an authorized region (Sydney) after verifying permissions; request an approved policy change if another region is required. Do not attempt to bypass organization controls.

### Incident 8 — SSH timeout after reopening laptop

**Symptoms:** `mission30-connect` could not connect to TCP 22; kubectl timed out; no local SSH tunnel listener.

**Evidence:** EC2 was running and passed status checks, but the security group allowed the previous client public IP rather than the current one.

**Resolution:** Update the existing SSH ingress rule to the current trusted public IP `/32`, reconnect, and verify Kubernetes readiness. Never open SSH to all IPv4 addresses just to fix this issue.

```bash
curl -fsS https://checkip.amazonaws.com
nc -vz -w 5 "$PUBLIC_IP" 22
ss -ltnp | grep ':16443'
kubectl --request-timeout=15s get nodes
```

An Elastic IP stabilizes the server address, not the client's public IP. Automated ingress updates and AWS Systems Manager Session Manager are potential future improvements, subject to authorization and configuration.

### Incident 9 — Harness Cloud runtime cannot resolve cluster DNS

**Symptoms:** `curl: (6) Could not resolve host: ui.retail.svc.cluster.local` from the default Harness Cloud VM.

**Cause:** The execution environment was outside the cluster DNS/network context. A successful request from the delegate confirmed that the service was reachable inside the cluster.

```bash
kubectl exec -n harness-delegate-ng deployment/mission30-delegate -- \
  curl -sS --connect-timeout 10 --max-time 20 -o /dev/null \
  -w 'HTTP Status: %{http_code}\n' http://ui.retail.svc.cluster.local:80
```

**Resolution:** Select Kubernetes runtime with the remote cluster connector and `harness-build` namespace. The step then ran in a temporary in-cluster pod. No public exposure of the application was needed.

### Incident 10 — Kubernetes connector not visible

**Symptoms:** Connector selection returned no suitable connector in the pipeline editor.

**Cause:** Pipeline was initially created in `default_project` while the connector was scoped to Retail.

**Resolution:** Create the pipeline in the correct Retail project and select the existing connector. Verify organization/project scope and permissions before recreating resources.

### Incident 11 — Image pull failure / wrong registry

**Symptoms:** Kubernetes attempted to pull the curl image from a Harness registry prefix where it did not exist.

**Resolution:** Create/select the Docker Hub connector and specify `curlimages/curl:8.12.1`. The subsequent execution started successfully. A later run reused the cached curl image on the node.

```bash
kubectl get pods -n harness-build
kubectl describe pod -n harness-build <execution-pod>
kubectl get events -n harness-build --sort-by=.lastTimestamp
```

Temporary pods may already have been cleaned up. Use Harness execution logs if they are unavailable.

### Incident 12 — Shell execution errors

**Symptoms:** `sh: set: line 1: illegal option -` and a later blank-command/not-found error.

**Possible causes:** Hidden characters, CRLF line endings or script formatting; not conclusively established. Harness already injected `set -e`.

**Resolution:** Replace the script with a clean single-line POSIX-compatible curl command. Avoid assuming Bash-specific syntax works in `sh`.

### Incident 13 — Intentional DNS failure with runtime inputs

**Symptoms:** `ui-invalid.retail.svc.cluster.local` failed to resolve; curl exit 6, HTTP 000.

**Cause:** Deliberately invalid service input.

**Resolution:** Restore `SERVICE_NAME=ui` and rerun. Recovery was reported successful. This validates parameterization and negative-test behavior without changing the application.

## 17. Additional Vault learning (separate local exercise)

A disposable local Vault dev server was used to explore KV secrets, authentication and policy concepts. This was not integrated into the working Harness pipeline. Dev mode is in-memory, automatically unsealed and unsuitable for production. Never commit root tokens, unseal keys or real secret values.

Key concepts: namespace (Enterprise isolation), auth method, auth mount path, role, policy, token and secrets engine. Future work: scoped authentication, least-privilege policies and Harness secret references.

## 18. Operational runbook and security

Before a practice session:

```bash
kubectl config current-context
kubectl --request-timeout=15s get nodes
kubectl get pods -n retail
kubectl get pods -n harness-delegate-ng
kubectl get pods -n argocd
kubectl get namespace harness-build
```

Verify the correct cluster, then run the preflight pipeline. If it fails, distinguish initialization, scheduling, image pulls, DNS, TCP connectivity and HTTP application errors.

At the end of a session, stop local port-forwards and SSH tunnels when no longer needed. Stop the EC2 instance if no workload must remain online. Stopping it makes the delegate and application unavailable until restarted. EBS storage and other resources can still incur charges; review AWS Billing and Budgets. Budget alerts are not a hard spending cap.

Do not commit kubeconfigs, SSH keys, cloud credentials, delegate tokens, secret manifests or company/client data. Use `.gitignore`, review staged changes and rotate any credentials accidentally exposed. Avoid copying enterprise project identifiers or internal configurations into this public learning repository.

## 19. Lab completion tracker

| Lab | Assignment | Status |
|---|---|---|
| 1 | AWS infrastructure provisioning | Completed |
| 2 | Remote Kubernetes configuration | Completed |
| 3 | Retail Store migration | Completed (workload redeployment) |
| 4 | Harness Delegate deployment | Completed |
| 5 | Kubernetes connector | Completed |
| 6 | GitHub connector | Completed (configuration) |
| 7 | Argo CD installation | Completed (installation) |
| 8 | Safe laptop cleanup | Reported completed; final inventory not rechecked |
| 9 | Retail Preflight Validation pipeline | Completed — HTTP 200 |
| 10 | Input sets and failure simulation | Runtime inputs, failure and recovery completed; saved input set usage needs confirmation |
| 11 | GitHub documentation | README prepared; commit/push and any required YAML export pending |

## 20. Key technical learnings

- A connector defines access configuration; a delegate performs supported operations; a runtime determines where a step executes.
- Kubernetes service DNS is scoped to the cluster network unless explicitly extended.
- A Running execution pod is not proof of a successful pipeline step.
- Runtime inputs decouple reusable logic from application-specific values.
- Negative tests validate failure detection; recovery tests demonstrate correct behavior after restoring valid inputs.
- CI and CD are different responsibilities. This lab validates connectivity, not source builds or application deployments.
- Infrastructure constraints, IAM/SCP boundaries, resource requests, probe behavior and network access all influence delivery reliability.

## 21. Future roadmap

- GitHub source checkout, build and unit tests in Harness CI.
- Container image build, Trivy scanning and publishing to an approved registry.
- Harness services, environments, infrastructure definitions and Helm deployments.
- Argo CD declarative GitOps applications and drift management.
- Vault integration, observability, rollback and approval workflows.
- Terraform-managed AWS infrastructure, private connectivity and eventually managed Kubernetes where appropriate.

These items are planned, not claimed as completed.

## 22. References

- AWS Retail Store: https://github.com/aws-containers/retail-store-sample-app
- AWS EC2 documentation: https://docs.aws.amazon.com/ec2/
- K3s documentation: https://docs.k3s.io/
- Kubernetes documentation: https://kubernetes.io/docs/
- Harness documentation: https://developer.harness.io/
- Argo CD documentation: https://argo-cd.readthedocs.io/
- curl documentation: https://curl.se/docs/manpage.html
- Vault documentation: https://developer.hashicorp.com/vault/docs

---

**Project status:** Remote infrastructure and reusable preflight validation operational in the lab. Documentation prepared from observed execution logs and reported completion. Full enterprise CI/CD implementation remains in progress.

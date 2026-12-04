# Testing & Validation Process

This repository defines a 3-tier testing process for validating the rootless OCI image, rendered Kubernetes manifests, and live cluster deployment, alongside local linting and Trivy security scans.

```text
┌─────────────────────────┐     ┌─────────────────────────┐     ┌─────────────────────────┐
│ Tier 1: Local Container │ ──> │ Tier 2: Podman Play     │ ──> │ Tier 3: K8s Cluster     │
│ Build & runtime verify  │     │ Validate K8s manifests  │     │ Live Helm verification  │
│ (compose.yml / upstream)│     │ (podman play kube)      │     │ (helm install)          │
└─────────────────────────┘     └─────────────────────────┘     └─────────────────────────┘
```

---

## Tier 1: Local Container Validation (`compose.yml` & `compose.upstream.yml`)

### Modified Gateway Image (`compose.yml`)

The [`compose.yml`](../compose.yml) configuration builds and runs the hardened Apache gateway locally using Podman Compose:

```sh
# Build and start the gateway container
mise run compose
# or: podman compose up -d --build

# View container logs
mise run logs
# or: podman compose logs -f

# Verify connectivity (with OIDC_ENABLED unset, returns src/index.html)
curl http://localhost:8080

# Stop the stack
mise run down
# or: podman compose down
```

**What this verifies:**
- Capability-free rootless image build (`APT::Sandbox::User=root`, `Dpkg::Options::=--force-not-root`).
- Unprivileged port binding on port `8080`.
- Startup script (`src/entrypoint.sh`) handling `OIDC_ENABLED` toggling and launching `apache2-foreground`.

### Baseline Upstream Comparison (`compose.upstream.yml`)

To compare against the unmodified upstream `php:8.5-apache-trixie` image in [`compose.upstream.yml`](../compose.upstream.yml):

```sh
podman compose -f compose.upstream.yml up -d
podman compose -f compose.upstream.yml down
```

---

## Tier 2: Local Kubernetes Manifest Testing (`mise run play`)

Before deploying to a live Kubernetes cluster, validate the rendered Helm chart manifests locally with Podman's built-in `play kube` command:

```sh
# Render templates and play Kubernetes manifests locally
mise run play

# Teardown the played pod and resources
mise run play-d
```

**How `mise run play` works:**
1. Runs the dependent `mise run helm-t` task:
   ```sh
   helm dependency build deploy/helm/
   helm template test deploy/helm/ > rendered.yaml
   ```
2. Executes `podman play kube rendered.yaml --publish-all`, creating a local pod applying the `Deployment` `securityContext` (`runAsNonRoot: true`, `runAsUser: 1031`, dropped capabilities, seccomp profile) and exposing port `8080`.

**Inspecting the local play deployment:**
```sh
podman pod ps
podman ps --filter "pod=apache-gateway"
curl http://localhost:8080
podman logs -f apache-gateway-pod-apache-gateway
```

**Teardown:**
```sh
mise run play-d
# or: podman play kube rendered.yaml --down
```

---

## Tier 3: Live Kubernetes Deployment (`mise run helm-i`)

Validate the Helm chart against a live Kubernetes cluster enforcing Pod Security Admission (`restricted`):

### 1. Cluster Prerequisites

```sh
kubectl config current-context
kubectl get ns default --show-labels
```

### 2. Linting & Template Validation

```sh
mise run helm-l
mise run helm-t
```

### 3. Install & Verify

```sh
# Install the Helm chart release
mise run helm-i
# or: helm install test deploy/helm/

# Check pod status and admission events
kubectl get pods -l app=apache-gateway
kubectl describe pod -l app=apache-gateway
kubectl logs -l app=apache-gateway -f
```

Verify HTTP access via port-forwarding:
```sh
kubectl port-forward svc/apache-gateway 8080:8080
curl http://localhost:8080
```

### 4. Uninstall

```sh
mise run helm-u
# or: helm uninstall test
```

---

## Linting & Trivy Security Scanning

```sh
# Run all repository checks (hadolint, shellcheck, helm-lint, trivy-config, actionlint, zizmor, yamllint, etc.)
mise run hk

# Scan deploy/ for Helm/IaC misconfigurations
mise run trivy-config

# Scan repository filesystem for vulnerabilities
mise run trivy-fs

# Build local linux/amd64 test image and scan it for CVEs with Trivy
mise run trivy-i
```

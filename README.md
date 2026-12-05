# OCI Apache Gateway

A hardened, rootless-ready **Apache / PHP OIDC Gateway** container image (`ghcr.io/joeckr/apache`) based on `php:8.6.0-apache-trixie` (with `curl` included for debugging and probes), paired with a reference Helm chart (`deploy/helm/`) engineered to build and run cleanly in restricted container and Kubernetes environments.

---

## Features

- **OpenID Connect (OIDC) Authentication**:
  - Pre-installs and enables Apache `auth_openidc` (`libapache2-mod-auth-openidc`), `rewrite`, and `apache2-utils`.
  - Dynamically generates `/tmp/apache-oidc/oidc.conf` at startup when `OIDC_ENABLED=true` (included via `/etc/apache2/conf-enabled/oidc-include.conf`), failing fast if required variables are missing, and cleans it up when disabled.
  - Configures `mod_auth_openidc` with `OIDCSessionType server-cache`, `OIDCForwardedHeaders X-Forwarded-Proto X-Forwarded-Host`, `OIDCRemoteUserClaim preferred_username`, and `IncludeOptional /etc/apache2/conf.d/*.conf` for modular VirtualHost extensions.
- **Rootless & Restricted Builder Compatible**:
  - Removes `_apt`-owned partial directories and runs `apt-get` with `-o APT::Sandbox::User=root` and `-o Dpkg::Options::=--force-not-root` so builds succeed even when capabilities are dropped.
  - Listens on unprivileged ports `8080` (`8443` for TLS) via `src/ports.conf` with GID `0` (`g+rwX`) permissions on `/var/www/html` and `/tmp/apache-oidc`, running cleanly with `readOnlyRootFilesystem: true`.
- **Reusable Helm Chart (`deploy/helm/`)**:
  - Deploys `apache-gateway` with Kubernetes PSS `restricted` defaults (`runAsNonRoot: true`, `runAsUser: 1031`, `capabilities.drop: ["ALL"]`, `seccompProfile: RuntimeDefault`, `automountServiceAccountToken: false`) and flexible `existingSecret` / chart-managed secret wiring.
- **Structured Documentation (`docs/`)**:
  - Dedicated guides for Helm chart consumption, hardened security architecture, and 3-tier validation.
- **Environment & Tooling (`mise` & `hk`)**:
  - `mise.toml`: Pinned tool versions (`helm`, `trivy`, `hadolint`, `shellcheck`, `betterleaks`, `addlicense`, `actionlint`, `zizmor`, `hk`, `pkl`, `tombi`, `yamllint`) and task aliases.
  - `hk.pkl`: Git hooks and checks enforcing Conventional Commits, branch protection, secret scanning, Dockerfile/shell/Helm linting, Trivy IaC config scanning, and workflow security audits.
- **GitHub Actions CI (`.github/workflows/`)**:
  - Reusable workflows powered by [`joeckr/ci-templates`](https://github.com/joeckr/ci-templates) (`v1.25.0`):
    - `lint.yml`: `actionlint`, `commitlint`, `hadolint`, and `shellcheck`.
    - `security.yml`: `betterleaks`, `sbom`, `trivy-fs`, `trivy-config` (`deploy/`), and `zizmor`.
    - `trivy-image.yml`: Scheduled weekly CVE scan of `ghcr.io/joeckr/apache:latest`.
    - `release.yml` & `test_release.yml`: Automated Semantic Versioning (including Dependabot bumps), `deploy/helm/Chart.yaml` version syncing, multi-arch OCI image builds/attestations, and PR dry-run checks.
    - `cleanup-ghcr.yml` & `dependabot-auto-merge.yml`: Scheduled GHCR untagged package cleanup and automated Dependabot PR merging.

---

## Documentation

Extended guides live under [`docs/`](docs/README.md):

- [Helm Chart & Configuration](docs/chart.md) — Consuming the image and Helm chart from `lab-*` repos, OIDC environment variables, `existingSecret` wiring, and chart values.
- [Security & Hardened Architecture](docs/security.md) — Capability-free rootless Dockerfile design, arbitrary UID / GID `0`, PSS `restricted` compliance matrix, and hardened Podman setup.
- [Testing & Validation](docs/testing.md) — 3-tier validation across Compose (`compose.yml`/`compose.upstream.yml`), `podman play kube`, live Kubernetes `helm install`, and Trivy scanning.

---

## Directory Structure

```text
.
├── .github/
│   ├── dependabot.yml
│   ├── FUNDING.yml
│   └── workflows/
│       ├── cleanup-ghcr.yml         # Weekly GHCR untagged image cleanup
│       ├── dependabot-auto-merge.yml
│       ├── lint.yml                 # actionlint, commitlint, hadolint, shellcheck
│       ├── release.yml              # Semantic release and multi-arch OCI image build
│       ├── security.yml             # betterleaks, sbom, trivy-fs, trivy-config, zizmor
│       ├── test_release.yml         # PR dry-run for release, Helm packaging, and OCI build
│       └── trivy-image.yml          # Weekly CVE scan of published image
├── deploy/
│   └── helm/
│       ├── Chart.yaml               # Helm chart definition (apache-gateway)
│       ├── values.yaml              # Default configuration values
│       ├── .helmignore              # Ignore rules for chart packaging
│       └── templates/               # Kubernetes manifests (Deployment, Service, Secret)
├── docs/
│   ├── README.md                    # Documentation index
│   ├── chart.md                     # Chart usage, OIDC env vars, and secret wiring
│   ├── security.md                  # Rootless architecture, PSS compliance, and Podman setup
│   └── testing.md                   # 3-tier validation and Trivy scanning guide
├── src/
│   ├── entrypoint.sh                # Startup OIDC config generator and Apache launcher
│   ├── index.html                   # Default landing page (/var/www/html/index.html)
│   └── ports.conf                   # Unprivileged Apache port config (8080 / 8443)
├── Dockerfile                       # Hardened php:8.6.0-apache-trixie OIDC gateway image
├── compose.yml                      # Local Compose stack building and running the gateway
├── compose.upstream.yml             # Baseline Compose stack using upstream php:8.5-apache-trixie
├── hk.pkl                           # hk git hooks and checks configuration
├── mise.toml                        # Mise tools and tasks
└── README.md
```

---

## Quick Start & Tasks

### Setup

```bash
# Install tools, git hooks, and repository settings
mise run install
```

### Available Tasks

Run tasks with `mise run <task>`:

| Task | Description | Command |
|---|---|---|
| `install` | Install tools, set up git hooks, and apply GitHub repo settings | `hk install --mise` (depends on `repo-settings`) |
| `repo-settings` | Enable delete-branch-on-merge, security alerts, and branch ruleset via `gh` | `gh repo edit ...` |
| `hk` (or `check`) | Run all linters and hook checks | `hk check --all` |
| `build` | Build local test container image for `linux/amd64` | `podman buildx build --platform linux/amd64 -t ghcr.io/joeckr/oci-modified:test . --load` |
| `compose` | Build and start local container stack with Podman Compose | `podman compose up -d --build` |
| `down` | Stop local Podman Compose stack | `podman compose down` |
| `logs` | View Podman Compose logs | `podman compose logs -f` |
| `play` | Render chart and test manifests locally with Podman Play Kube | `podman play kube rendered.yaml --publish-all` |
| `play-d` | Stop and remove Podman Play Kube pods | `podman play kube rendered.yaml --down` |
| `helm-d` | Build Helm chart dependencies | `helm dependency build deploy/helm/` |
| `helm-l` | Lint Helm chart | `helm lint deploy/helm/` |
| `helm-t` | Render Helm chart templates to `rendered.yaml` | `helm template test deploy/helm/ > rendered.yaml` |
| `helm-i` | Install Helm chart to current Kubernetes cluster | `helm install test deploy/helm/` |
| `helm-u` | Uninstall Helm chart release from cluster | `helm uninstall test` |
| `trivy-config` | Scan `deploy/` for IaC misconfigurations | `trivy config --severity CRITICAL,HIGH --exit-code 1 deploy` |
| `trivy-fs` | Scan repository filesystem for security vulnerabilities | `trivy fs .` |
| `trivy-i` | Build and scan the container image with Trivy | `trivy image ghcr.io/joeckr/oci-modified:test` |

---

## Conventional Commits & Releases

Commits must follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:
- `feat: add new feature` -> Triggers a **minor** release (e.g., `v0.4.0` -> `v0.5.0`).
- `fix: resolve issue` -> Triggers a **patch** release (e.g., `v0.4.0` -> `v0.4.1`).
- `feat!: breaking change` -> Triggers a **major** release.
- `chore:`, `docs:`, `ci:`, `test:`, `refactor:` -> Maintenance changes (no release bump).

Upon merging to `main`, the `release.yml` workflow automatically computes the next version, updates `version` and `appVersion` in `deploy/helm/Chart.yaml`, creates a Git tag, publishes a GitHub Release, and builds and pushes the signed multi-arch `ghcr.io/joeckr/apache` OCI image.

## Support

If you find this project useful, consider supporting my work on [Ko-fi](https://ko-fi.com/joeckr):

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/joeckr)

## License

Licensed under the Apache License, Version 2.0. Please refer to the [LICENSE](LICENSE) file for details. This license applies to the repository files (Dockerfiles, scripts, configurations, and Helm charts); upstream software packaged inside the container image retains its respective license (documented in the published SBOM).

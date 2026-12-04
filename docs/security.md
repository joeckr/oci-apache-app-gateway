# Security & Hardened Architecture

Building and running Apache / PHP container images in restricted environments (such as rootless Podman configured with `userns = "auto"` and `default_capabilities = ["NET_BIND_SERVICE"]`, or Kubernetes clusters enforcing **Pod Security Standards**) requires eliminating privileged build and runtime assumptions.

---

## Rootless Dockerfile Architecture

Standard `php:<version>-apache-trixie` images listen on privileged port `80` by default, do not bundle OIDC modules, and rely on Debian `apt-get` / `dpkg` operations (`seteuid` to `_apt` and `chown` on unpacked package directories) that fail in unprivileged container builders where `CAP_SETUID`, `CAP_DAC_OVERRIDE`, `CAP_CHOWN`, and `CAP_FOWNER` are dropped.

The [`Dockerfile`](../Dockerfile) (based on `docker.io/library/php:8.6.0-apache-trixie`) addresses each constraint:

- **Capability-Free Package Installation**: Standard Debian base images pre-create `/var/lib/apt/lists/partial` and `/var/cache/apt/archives/partial` owned by `_apt:root` (`42:0`, mode `0700`), and `.deb` packages like `libapache2-mod-auth-openidc` unpack cache directories owned by `www-data`. The `Dockerfile` removes pre-existing `_apt` partial directories and passes `-o APT::Sandbox::User=root` and `-o Dpkg::Options::=--force-not-root` so `apt-get` and `dpkg` succeed without `CAP_SETUID`, `CAP_SETGID`, `CAP_DAC_OVERRIDE`, or `CAP_CHOWN`.
- **Arbitrary UID / Group `0` Permissions**: Recreates `/var/www/html` and sets `chgrp -R 0` and `chmod -R g+rwX` on `/var/www/html` and `/etc/apache2/conf-enabled/` without relying on `chown` to non-root UIDs, allowing any dynamic non-root UID in GID `0` to read and write runtime files.
- **Unprivileged Ports**: Replaces `/etc/apache2/ports.conf` with [`src/ports.conf`](../src/ports.conf) so Apache binds to port `8080` (`8443` for SSL/GnuTLS) instead of privileged ports `80`/`443`.

---

## Kubernetes PSS `restricted` Standards & Compliance Matrix

The Helm chart in [`deploy/helm/`](../deploy/helm/) enforces hardened pod defaults:

- **Non-Root Execution**: `podSecurityContext.runAsNonRoot: true`, `runAsUser: 1031`, and `fsGroup: 1031`.
- **Drop All Capabilities**: `securityContext.capabilities.drop: ["ALL"]`.
- **No Privilege Escalation**: `securityContext.allowPrivilegeEscalation: false`.
- **RuntimeDefault Seccomp**: `podSecurityContext.seccompProfile.type: RuntimeDefault`.
- **Credential Protection**: `automountServiceAccountToken: false` on the pod spec.
- **Read-Only Root Filesystem (`KSV-0014`)**: `securityContext.readOnlyRootFilesystem` is intentionally kept `false` and scoped in [`.trivyignore.yaml`](../.trivyignore.yaml) (loaded via [`trivy.yaml`](../trivy.yaml)) to `templates/deployment.yaml`. `src/entrypoint.sh` writes or removes `/etc/apache2/conf-enabled/oidc.conf` at container startup inside `/etc/apache2/conf-enabled/`, which also contains baked-in Apache/PHP configuration symlinks (such as `docker-php.conf`). Mounting an `emptyDir` over `/etc/apache2/conf-enabled/` would mask those baked-in configurations.

### Compliance Matrix

| Security Dimension | Restricted Standard Requirement | Implementation in This Repo |
|---|---|---|
| **Build Execution** | Unprivileged / rootless builder compatible | Builds cleanly under rootless Podman/Buildah with dropped capabilities (`mise run build` / `mise run compose`) |
| **APT / Dpkg Sandboxing** | No `CAP_SETUID` / `CAP_CHOWN` during build | `APT::Sandbox::User=root` & `Dpkg::Options::=--force-not-root` |
| **Workload Execution** | Non-root UID (`runAsNonRoot: true`) | `runAsNonRoot: true`, `runAsUser: 1031`, `fsGroup: 1031` in `deploy/helm/values.yaml` |
| **Group Permissions** | GID `0` (`root` group) with `g+rwX` | `chgrp -R 0` & `chmod -R g+rwX` on `/var/www/html` and `/etc/apache2/conf-enabled/` |
| **Capabilities** | Must drop `ALL` capabilities | `capabilities.drop: ["ALL"]` in `deploy/helm/` |
| **Privilege Escalation** | Prohibited (`allowPrivilegeEscalation: false`) | Configured in Helm `securityContext` |
| **Seccomp Profile** | `RuntimeDefault` or `Localhost` | `seccompProfile: { type: RuntimeDefault }` |
| **Service Account Token** | Disabled unless required | `automountServiceAccountToken: false` in pod spec |
| **Port Binding** | Unprivileged (`> 1024`) | Listens on port `8080` (`EXPOSE 8080`, `8443` for TLS) |
| **Root Filesystem** | Scoped exception (`KSV-0014`) | `readOnlyRootFilesystem: false` (documented in `.trivyignore.yaml` because `entrypoint.sh` writes `oidc.conf` into `/etc/apache2/conf-enabled/`) |

---

## Local Environment & Hardened Podman Setup

To ensure containerized applications and Helm charts tested locally run cleanly when deployed to hardened Kubernetes environments, this repository is designed to be used alongside the Podman configuration in [joeckr/dotfiles](https://github.com/joeckr/dotfiles).

The dotfiles repository provides a centralized [`containers.conf`](https://github.com/joeckr/dotfiles/blob/main/containers/containers.conf) (deployed to `~/.config/containers/containers.conf`) that configures Podman to enforce rootless and hardened container runtime restrictions in testing:

| Security Rule | Podman Configuration | Description |
|---|---|---|
| **Random UID (`MustRunAsRange`)** | `userns = "auto"` | Allocates dynamic subordinate UID/GID ranges from `/etc/subuid` and `/etc/subgid`. Containers run unprivileged without mapping host root. |
| **Drop Capabilities** | `default_capabilities = ["NET_BIND_SERVICE"]` | Drops standard root capabilities (`CHOWN`, `DAC_OVERRIDE`, `FOWNER`, `SETUID`, `SETGID`, `SYS_CHROOT`, etc.) and permits only `NET_BIND_SERVICE`. |
| **Disallow Privileged** | `privileged = false` | Disallows privileged container execution by default. |
| **Seccomp Profile** | `seccomp_profile = "/usr/share/containers/seccomp.json"` | Enforces the runtime default seccomp profile (`RuntimeDefault`). |
| **Namespace Isolation** | `cgroupns`, `ipcns`, `pidns`, `utsns = "private"` | Enforces private container namespaces (host namespaces are forbidden in restricted profiles). |

### macOS Podman Machine Integration

On macOS, the dotfiles installer script (`brew/podman.sh`) automates the machine lifecycle:

1. Deploys `containers/containers.conf` to `~/.config/containers/containers.conf` on the host.
2. Initializing `podman machine init` automatically mounts `~/.config/containers` into `/etc/containers` inside the Fedora CoreOS VM.
3. Automatically symlinks `/etc/containers/containers.conf` to the VM user's config (`~core/.config/containers/containers.conf`) and restarts the Podman API service so all container executions immediately enforce these constraints.

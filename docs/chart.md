# Reference Helm Chart & Configuration

The reference Helm chart in [`deploy/helm/`](../deploy/helm/) demonstrates deploying the hardened **OCI Apache Gateway** (`ghcr.io/joeckr/apache`) to Kubernetes (and renders cleanly to Podman Play Kube) with Pod Security Standards (`restricted`) defaults, HTTP `livenessProbe`/`readinessProbe` checks on `/`, and flexible secret wiring.

> **Note**: This chart is maintained as a **reference chart only** — CI validates packaging via `dry-run: true` in both `test_release.yml` and `release.yml`, and does not publish the chart to GHCR.

---

## Consuming from `lab-*` Repositories

1. **Directly referencing the OCI image** (`ghcr.io/joeckr/apache:<version>`) in a custom workload or `compose.yml`, mounting additional Apache route/proxy snippets under `/etc/apache2/conf.d/*.conf` (included automatically via `IncludeOptional /etc/apache2/conf.d/*.conf` inside the `:8080` VirtualHost when `OIDC_ENABLED=true`).
2. **Using [`deploy/helm/`](../deploy/helm/) as a reference template** (`apache-gateway`, including configurable `app.livenessProbe` and `app.readinessProbe` on port `8080`):
   - Chart metadata (`version` and `appVersion` in [`deploy/helm/Chart.yaml`](../deploy/helm/Chart.yaml)) is automatically kept in sync with semantic releases.
   - When `app.tag` is left empty (`""`), the Deployment defaults to `.Chart.AppVersion`, keeping the container image tag aligned with the chart version.

```sh
# Install directly from the local chart with custom values
helm install apache-gateway deploy/helm/ -f my-values.yaml
```

---

## Configuration & Environment Variables

The gateway is configured at runtime via environment variables passed through `app.env` (for non-sensitive settings) or `secret` (for OIDC credentials):

| Variable | Default | Description |
|---|---|---|
| `OIDC_ENABLED` | *(unset)* | Set to `"true"` to generate `/tmp/apache-oidc/oidc.conf` and enforce OIDC authentication on `<Location />`. When unset or not `"true"`, `src/entrypoint.sh` skips OIDC and removes any stale `oidc.conf`. |
| `OIDC_ISSUER` | *(required when enabled)* | OIDC provider metadata URL (`OIDCProviderMetadataURL`, e.g., `https://idp.example.com/realms/main/.well-known/openid-configuration`). |
| `OIDC_CLIENT_ID` | *(required when enabled)* | OIDC relying party client ID (`OIDCClientID`). |
| `OIDC_CLIENT_SECRET` | *(required when enabled)* | OIDC relying party client secret (`OIDCClientSecret`). |
| `OIDC_REDIRECT_URI` | *(required when enabled)* | Base application URL (`OIDCRedirectURI` appends `/redirect_uri`, e.g., `https://app.example.com`). |
| `OIDC_SSL_VERIFY` | *(required when enabled)* | Controls TLS certificate validation for the OIDC provider (`OIDCSSLValidateServer`, e.g., `On` or `Off`). |
| `OIDC_SESSION_SECRET` | *(required when enabled)* | Crypto passphrase used by `mod_auth_openidc` (`OIDCCryptoPassphrase`). |
| `SERVER_NAME` | `local` | Apache `ServerName` directive for `<VirtualHost *:8080>`. |

When `OIDC_ENABLED=true`, `src/entrypoint.sh` validates all required variables at startup (failing fast if any are missing) and generates `/tmp/apache-oidc/oidc.conf` (included via `/etc/apache2/conf-enabled/oidc-include.conf`) with:
- `OIDCSessionType server-cache`
- `OIDCForwardedHeaders X-Forwarded-Proto X-Forwarded-Host`
- `OIDCRemoteUserClaim preferred_username`
- `IncludeOptional /etc/apache2/conf.d/*.conf` for modular VirtualHost extensions

---

## Secret Wiring (`existingSecret` vs Chart-Managed)

The chart supports injecting environment variables (such as `OIDC_CLIENT_SECRET` and `OIDC_SESSION_SECRET`) via `envFrom.secretRef`:

- **Externally managed secret (recommended for clusters / External Secrets Operator)**:
  ```yaml
  secret:
    create: false
    existingSecret: "apache-gateway-oidc"
  ```
  When `secret.existingSecret` is set, the chart does not render `templates/secret.yaml` and mounts the named Kubernetes `Secret` directly via `envFrom`.

- **Chart-managed secret (local / lab prototyping)**:
  ```yaml
  secret:
    create: true
    existingSecret: ""
    data:
      OIDC_ENABLED: "true"
      OIDC_ISSUER: "https://idp.example.com/realms/main/.well-known/openid-configuration"
      OIDC_CLIENT_ID: "apache-gateway"
      OIDC_CLIENT_SECRET: "replace-me"
      OIDC_REDIRECT_URI: "https://app.example.com"
      OIDC_SSL_VERIFY: "On"
      OIDC_SESSION_SECRET: "replace-me"
  ```
  When `secret.create: true` and `existingSecret` is empty, the chart creates `<app.name>-secret` and adds a `checksum/secret` pod annotation so updates trigger a rolling restart.

---

## Key Values Reference

See [`deploy/helm/values.yaml`](../deploy/helm/values.yaml) for the complete default configuration:

| Value | Default | Description |
|---|---|---|
| `app.name` | `apache-gateway` | Deployment name, container name, and `app` label. |
| `app.image` | `ghcr.io/joeckr/apache` | OCI container image repository. |
| `app.tag` | `""` | Image tag override (defaults to `.Chart.AppVersion`). |
| `app.pullPolicy` | `IfNotPresent` | Image pull policy. |
| `app.replicaCount` | `1` | Number of pod replicas. |
| `app.port` | `8080` | Unprivileged container listening port (`src/ports.conf`). |
| `app.env` | `[{ name: SERVER_NAME, value: "local" }]` | Non-sensitive container environment variables. |
| `app.resources.limits` | `cpu: 250m`, `memory: 256Mi` | Container CPU and memory limits. |
| `app.podSecurityContext` | `runAsNonRoot: true`, `runAsUser: 1031`, `fsGroup: 1031`, `seccompProfile: RuntimeDefault` | Pod-level PSS `restricted` security context. |
| `app.securityContext` | `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]` | Container-level security context (`emptyDir` mounts provided for `/tmp`, `/var/run/apache2`, and `/var/lock/apache2`). |
| `app.podAnnotations` | `{}` | Optional additional pod template annotations. |
| `app.tolerations` | `control-plane` & `master` `NoSchedule` | Default single-node / lab cluster tolerations. |
| `service.name` | `apache-gateway` | Kubernetes `Service` name. |
| `service.type` | `NodePort` | Kubernetes `Service` type (`ClusterIP`, `NodePort`, `LoadBalancer`). |
| `service.port` | `8080` | Exposed `Service` port targeting `app.port`. |
| `secret.create` | `false` | Create a chart-managed `Opaque` `Secret` from `secret.data`. |
| `secret.existingSecret` | `""` | Name of an existing `Secret` to mount via `envFrom`. |
| `secret.data` | `{}` | Key/value pairs written to `stringData` when `secret.create: true`. |

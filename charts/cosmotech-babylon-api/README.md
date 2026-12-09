# cosmotech-babylon-api

![Version: 0.1.0](https://img.shields.io/badge/Version-0.1.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 5.5.7](https://img.shields.io/badge/AppVersion-5.5.7-informational?style=flat-square)

Cosmo Tech Babylon API

HTTP API that runs Babylon `apply` / `destroy` operations as Kubernetes Jobs.
The release namespace is the tenant: every operation targets this namespace.

## Architecture

The chart deploys:

| Resource | Purpose |
| --- | --- |
| `Deployment` | The Babylon API (port `8000`, health probe on `/healthz`). |
| `Service` | In-cluster access to the API (no Ingress). |
| `ServiceAccount` (api) | Used by the API: only submits and watches its worker Jobs. |
| `ServiceAccount` (worker) | Used by the worker Jobs: holds the tenant lock (Leases) and does the real Babylon work. |
| `Role` / `RoleBinding` x2 | Least-privilege RBAC for each identity. |

The worker Jobs use the same image as the API, with the same pull secret,
node selector and tolerations.

## Install

```bash
helm install babylon-api charts/cosmotech-babylon-api \
  --namespace ${NAMESPACE} \
  --set image.pullSecret=<pullsecret> \
  --set worker.secretName=<secretname>
```

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| allowedGitHosts | string | `"github.com"` | Comma-separated list of git hosts the API accepts in `repository.url` |
| api.serviceAccountName | string | `"cosmotech-babylon-api"` | ServiceAccount name used by the Babylon API Deployment |
| fullnameOverride | string | `""` | Override the fully qualified app name |
| image | object | `{"pullPolicy":"IfNotPresent","pullSecret":"","repository":"registry.cosmotech.com/product/cosmotech-babylon-api","tag":""}` | Image used by the API Deployment AND by the worker Jobs (same image, different command) |
| image.pullPolicy | string | `"IfNotPresent"` | Image pull policy |
| image.pullSecret | string | `""` | Existing docker-registry Secret used to pull the image (also used by worker Jobs) |
| image.repository | string | `"registry.cosmotech.com/product/cosmotech-babylon-api"` | Image repository |
| image.tag | string | `""` | Image tag (defaults to .Chart.AppVersion) |
| nameOverride | string | `""` | Override the chart name |
| networkPolicy | object | `{"enabled":true}` | Network policy label (`networking/traffic-allowed: "yes"`) on pods |
| nodeSelector | object | `{}` | Node selector (API pod AND worker Jobs) |
| podSecurityContext | object | `{"fsGroup":65532,"runAsGroup":65532,"runAsNonRoot":true,"runAsUser":65532,"seccompProfile":{"type":"RuntimeDefault"}}` | Security context injected at pod level |
| replicaCount | int | `1` | Number of replicas for the Babylon API Deployment |
| resources | object | `{"limits":{"ephemeral-storage":"2Gi","memory":"256Mi"},"requests":{"cpu":"50m","ephemeral-storage":"50Mi","memory":"128Mi"}}` | Container resources |
| securityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"readOnlyRootFilesystem":true}` | Security context injected at container level |
| service.port | int | `80` | Service port |
| service.type | string | `"ClusterIP"` | Service type |
| tolerations | list | `[]` | Tolerations (API pod AND worker Jobs). Empty = none. |
| worker.secretName | string | `""` | Name of an existing Secret injected in the worker Jobs with `envFrom` (e.g. BABYLON_API_GIT_TOKEN, Keycloak client secret...). Empty = none. |
| worker.serviceAccountName | string | `"cosmotech-babylon-worker"` | ServiceAccount name used by the worker Jobs |

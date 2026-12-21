# cosmotech-kubernetes-rollout-on-image-update

![Version: 0.1.0](https://img.shields.io/badge/Version-0.1.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 0.1.0](https://img.shields.io/badge/AppVersion-0.1.0-informational?style=flat-square)

Restarts Deployments in its own namespace when their image tag points to a new digest on the registry.

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| image.pullPolicy | string | `"Always"` |  |
| image.repository | string | `"registry.cosmotech.com/product/rollout-on-image-update"` |  |
| image.tag | string | `"0.1.0"` |  |
| imagePullSecrets[0].name | string | `"registry-auth-cosmotech"` |  |
| intervalSeconds | int | `60` |  |
| registryCredentialsSecret | string | `"registry-auth-cosmotech"` |  |
| resources.limits.cpu | string | `"40m"` |  |
| resources.limits.ephemeral-storage | string | `"100Mi"` |  |
| resources.limits.memory | string | `"128Mi"` |  |
| resources.requests.cpu | string | `"20m"` |  |
| resources.requests.ephemeral-storage | string | `"50Mi"` |  |
| resources.requests.memory | string | `"64Mi"` |  |
| services[0].deployment | string | `"cosmotech-asset-data-layer"` |  |
| services[1].deployment | string | `"cosmotech-business-webapp-server"` |  |

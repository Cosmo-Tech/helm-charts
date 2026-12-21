<!--
SPDX-FileCopyrightText: Copyright (C) 2022-2026 Cosmo Tech
SPDX-License-Identifier: MIT
-->
# Cosmo Tech Helm Charts

This repository contains the Cosmo Tech helm charts for deploying various components of the Cosmo Tech Platform.

## Charts

- [Cosmo Tech API](charts/cosmotech-api)
- [Cosmo Tech Asset Agentic App](charts/cosmotech-asset-agentic-app)
- [Cosmo Tech Asset Data Layer API](charts/cosmotech-asset-data-layer-api)
- [Cosmo Tech Asset Investment Planning API](charts/cosmotech-asset-investment-planning-api)
- [Cosmo Tech Asset Investment Planning Webapp](charts/cosmotech-asset-investment-planning-webapp)
- [Cosmo Tech Babylon API](charts/cosmotech-babylon-api)
- [Cosmo Tech Business Webapp](charts/cosmotech-business-webapp)
- [Cosmo Tech Copilot API](charts/cosmotech-copilot-api)
- [Cosmo Tech Gateway](charts/cosmotech-gateway)
- [Cosmo Tech Kubernetes backup](charts/cosmotech-kubernetes-backup)
- [Cosmo Tech Kubernetes rollout on image update](charts/cosmotech-kubernetes-rollout-on-image-update)
- [Cosmo Tech Kubernetes workload scaler](charts/cosmotech-kubernetes-workload-scaler)
- [Cosmo Tech Modeling API](charts/cosmotech-modeling-api)

## Installation

Add the helm repository and update:
```bash
helm repo add cosmotech https://cosmo-tech.github.io/helm-charts/
helm repo update
```

Deploy chart:
```bash
helm install mychartname cosmotech/chartname --version X.Y.Z
```

## License
![MIT License](LICENSE)
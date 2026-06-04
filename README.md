![Atea](https://img.shields.io/badge/Atea-flat?style=for-the-badge&logoColor=white&color=%23008A00)
![DevSecOps](https://img.shields.io/badge/DevSecOps-flat?style=for-the-badge&logoColor=white&color=%23EE0000)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-flat?style=for-the-badge&logoColor=white&color=%232088FF)
![Status](https://img.shields.io/badge/Status-Not%20Ready-red?style=for-the-badge)
<!-- ![Status](https://img.shields.io/badge/Status-Ready-brightgreen?style=for-the-badge) -->

# Security Pipeline - Reusable Workflows

Centralized, reusable GitHub Actions workflows for the Security Pipeline Platform. Consumed by all application repositories via `workflow_call`.

## Available Workflows

| Workflow | Purpose | Trigger |
|----------|---------|---------|
| `security-gate-sast.yml` | Semgrep + gosec static analysis | PR |
| `security-gate-secrets.yml` | Gitleaks secret detection | PR |
| `security-gate-sca.yml` | Trivy CVE scan + CycloneDX SBOM | Post-build |
| `security-gate-dast.yml` | OWASP ZAP baseline/full scan | Post-deploy (staging) |
| `supply-chain-build.yml` | Docker build + Cosign sign + ACR push | Push to main |
| `deploy-verified-release.yml` | Cosign verify + Container Apps deploy + health check + rollback | Post-build |

## Usage

Reference workflows from any application repo:

```yaml
jobs:
  sast:
    uses: sirhaffy/devsecops-001-workflows/.github/workflows/security-gate-sast.yml@main
    with:
      go-version: "1.26"
      webhook-url: ${{ vars.SCAN_DASHBOARD_URL }}/api/v1/scans
    secrets:
      webhook-api-key: ${{ secrets.SCAN_DASHBOARD_API_KEY }}

  secrets:
    uses: sirhaffy/devsecops-001-workflows/.github/workflows/security-gate-secrets.yml@main
    with:
      webhook-url: ${{ vars.SCAN_DASHBOARD_URL }}/api/v1/scans
    secrets:
      webhook-api-key: ${{ secrets.SCAN_DASHBOARD_API_KEY }}

  build:
    uses: sirhaffy/devsecops-001-workflows/.github/workflows/supply-chain-build.yml@main
    with:
      registry: ${{ needs.prepare.outputs.registry }}
      image-name: my-app

  deploy:
    uses: sirhaffy/devsecops-001-workflows/.github/workflows/deploy-verified-release.yml@main
    with:
      image-ref: ${{ needs.build.outputs.image-ref }}
      container-app-name: ca-my-app-s
      resource-group: rg-dso-workloads-p
      environment: staging
    secrets:
      GRAFANA_ANNOTATION_TOKEN: ${{ secrets.GRAFANA_ANNOTATION_TOKEN }}
```

## Prerequisites

Consuming repositories need these GitHub configurations:

### Variables

| Variable | Description |
|----------|-------------|
| `AZURE_CLIENT_ID` | OIDC app registration client ID |
| `AZURE_TENANT_ID` | Azure tenant ID |
| `AZURE_SUBSCRIPTION_ID` | Target subscription |
| `SCAN_DASHBOARD_URL` | Scan relay endpoint URL |
| `GRAFANA_URL` | Grafana endpoint (for annotations) |
| `APP_MANAGED_IDENTITY_CLIENT_ID` | App's managed identity (for workload auth) |
| `AZURE_MONITOR_INGESTION_ENDPOINT` | DCE URL (relay only) |
| `AZURE_MONITOR_DCR_IMMUTABLE_ID` | DCR ID (relay only) |

### Secrets

| Secret | Description |
|--------|-------------|
| `SCAN_DASHBOARD_API_KEY` | API key for scan relay |
| `GRAFANA_ANNOTATION_TOKEN` | Grafana service account token |

### Repository Access

This repository must be accessible to consuming repos. For private repos within the same organization, configure:

Settings > Actions > General > Access > "Accessible from repositories in the organization"

Or for cross-org/user repos, the workflows repo must be public.

## Versioning

Pin to a specific commit SHA or tag for stability:

```yaml
uses: sirhaffy/devsecops-001-workflows/.github/workflows/security-gate-sast.yml@v1
```

Tags:
- `@main` - latest (development)
- `@v1` - stable release (recommended)

## Security Model

All workflows follow these principles:

1. **Pinned actions** - All third-party actions use full SHA pins
2. **Minimal permissions** - Each workflow declares only required permissions
3. **No secret logging** - Webhook posts never include secret values
4. **Signed artifacts** - Container images are Cosign-signed (keyless/OIDC)
5. **Verified deploys** - Signature verification before every deployment
6. **Automatic rollback** - Failed health checks trigger rollback to previous image

![Atea](https://img.shields.io/badge/Atea-flat?style=for-the-badge&logoColor=white&color=%23008A00)
![DevSecOps](https://img.shields.io/badge/DevSecOps-flat?style=for-the-badge&logoColor=white&color=%23EE0000)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-flat?style=for-the-badge&logoColor=white&color=%232088FF)
![Status](https://img.shields.io/badge/Status-Not%20Ready-red?style=for-the-badge)
<!-- ![Status](https://img.shields.io/badge/Status-Ready-brightgreen?style=for-the-badge) -->

# Security Pipeline - Reusable Workflows

Centralized, reusable GitHub Actions workflows for the Security Pipeline Platform. This repository is the **single source of truth** for all CI/CD security gates and deployment workflows.

## Delivery Model

This repository is developed and maintained by Atea. At customer onboarding, the workflows repo is delivered as a copy into the customer's GitHub organization.

```
Atea GitHub (development)               Customer GitHub
─────────────────────────               ───────────────
devsecops-001-workflows                 <org>/devsecops-workflows (internal)
  - develop + test                         - copy delivered at onboarding
  - tag releases (v1, v2...)               - pinned to release tag
                                           - all customer app repos reference it:
                                             uses: <org>/devsecops-workflows/...@v1
```

### Why this model?

GitHub Actions only allows `uses:` references to reusable workflows in:
1. The same repository (local path)
2. A **public** repository (any GitHub account)
3. An **internal** repository within the **same organization**

Since the customer's app repos and the workflows repo must be in the same org for private/internal access, the workflows repo lives in the customer's org. Updates are delivered as new tagged releases.

### Customer setup

1. Receive the workflows repo into your GitHub Organization
2. Set repository visibility to **Internal**
3. Navigate to Settings > Actions > General > Access
4. Select "Accessible from repositories in the organization"
5. All repos in the org can now reference workflows with:
   ```yaml
   uses: <your-org>/devsecops-workflows/.github/workflows/security-gate-sast.yml@v1
   ```

### Updating workflows

When Atea delivers a new version:
1. Atea provides a new release (tag) of this repository
2. Customer merges the update into their copy
3. Customer updates the tag reference in their app repos (e.g. `@v1` to `@v2`)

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

Reference workflows from your organization's copy:

```yaml
jobs:
  sast:
    uses: <your-org>/devsecops-workflows/.github/workflows/security-gate-sast.yml@v1
    with:
      go-version: "1.26"
      webhook-url: ${{ vars.SCAN_DASHBOARD_URL }}/api/v1/scans
    secrets:
      webhook-api-key: ${{ secrets.SCAN_DASHBOARD_API_KEY }}

  secrets:
    uses: <your-org>/devsecops-workflows/.github/workflows/security-gate-secrets.yml@v1
    with:
      webhook-url: ${{ vars.SCAN_DASHBOARD_URL }}/api/v1/scans
    secrets:
      webhook-api-key: ${{ secrets.SCAN_DASHBOARD_API_KEY }}

  build:
    uses: <your-org>/devsecops-workflows/.github/workflows/supply-chain-build.yml@v1
    with:
      registry: ${{ needs.prepare.outputs.registry }}
      image-name: my-app

  deploy:
    uses: <your-org>/devsecops-workflows/.github/workflows/deploy-verified-release.yml@v1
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

This repository must be accessible to all application repos in the customer's organization.

**Customer org (recommended):** Set visibility to Internal and enable Actions access:
Settings > Actions > General > Access > "Accessible from repositories in the organization"

**Development (Atea):** This repo is public on sirhaffy/ for development and demo purposes.
The customer receives a copy in their own org at onboarding.

## Versioning

Pin to a commit SHA for maximum security (recommended), or a release tag for convenience:

```yaml
# SHA pin (immutable, recommended for production)
uses: <your-org>/devsecops-workflows/.github/workflows/security-gate-sast.yml@9dbde2b...

# Tag pin (convenient, but tags can be moved)
uses: <your-org>/devsecops-workflows/.github/workflows/security-gate-sast.yml@v1
```

SHA pinning prevents supply chain attacks where a tag is moved to point at malicious code.
Use `git log --oneline` in the workflows repo to find the current SHA for a release.

Reference options:
- `@<full-sha>` - immutable commit reference (most secure)
- `@v1` - release tag (convenient, verify trust in repo maintainers)
- `@main` - latest (development only, never in production)

## Security Model

All workflows follow these principles:

1. **Pinned actions** - All third-party actions use full SHA pins
2. **Minimal permissions** - Each workflow declares only required permissions
3. **No secret logging** - Webhook posts never include secret values
4. **Signed artifacts** - Container images are Cosign-signed (keyless/OIDC)
5. **Verified deploys** - Signature verification before every deployment
6. **Automatic rollback** - Failed health checks trigger rollback to previous image

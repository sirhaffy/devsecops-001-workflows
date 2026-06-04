![Atea](https://img.shields.io/badge/Atea-flat?style=for-the-badge&logoColor=white&color=%23008A00)
![DevSecOps](https://img.shields.io/badge/DevSecOps-flat?style=for-the-badge&logoColor=white&color=%23EE0000)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-flat?style=for-the-badge&logoColor=white&color=%232088FF)
![Status](https://img.shields.io/badge/Status-Not%20Ready-red?style=for-the-badge)
<!-- ![Status](https://img.shields.io/badge/Status-Ready-brightgreen?style=for-the-badge) -->

# Security Pipeline - Reusable Workflows

Single source of truth for all CI/CD security gates and deployment workflows. Delivered as a copy to the customer's GitHub organization at onboarding.

## Workflows

| Workflow | Purpose |
|----------|---------|
| `security-gate-sast.yml` | Semgrep + gosec + optional AI triage |
| `security-gate-secrets.yml` | Gitleaks secret detection |
| `security-gate-sca.yml` | Trivy CVE scan + CycloneDX SBOM |
| `security-gate-dast.yml` | OWASP ZAP baseline/full scan |
| `supply-chain-build.yml` | Docker build + Cosign sign + ACR push |
| `deploy-verified-release.yml` | Cosign verify + Container App deploy + health check + rollback |

## Quick Start

```yaml
jobs:
  sast:
    uses: <your-org>/devsecops-workflows/.github/workflows/security-gate-sast.yml@v1
    with:
      go-version: "1.26"
      webhook-url: ${{ vars.SCAN_DASHBOARD_URL }}/api/v1/scans
    secrets:
      webhook-api-key: ${{ secrets.SCAN_DASHBOARD_API_KEY }}
```

## Customer Setup

1. Receive this repo into your GitHub Organization
2. Set visibility to **Internal**
3. Settings > Actions > General > Access > "Accessible from repositories in the organization"
4. Reference with `uses: <org>/devsecops-workflows/.github/workflows/xxx.yml@v1`

## Versioning

```yaml
# SHA pin (immutable, recommended for production)
uses: <org>/devsecops-workflows/.github/workflows/xxx.yml@<full-sha>

# Tag pin (convenient)
uses: <org>/devsecops-workflows/.github/workflows/xxx.yml@v1
```

## Documentation

For detailed information see the [docs/](https://github.com/sirhaffy/devsecops-001/tree/main/docs) in the main project:

- [Workflows Delivery Model](https://github.com/sirhaffy/devsecops-001/blob/main/docs/workflows-delivery.md)
- [CI/CD Pipeline](https://github.com/sirhaffy/devsecops-001/blob/main/docs/ci-cd.md)
- [Configuration Reference](https://github.com/sirhaffy/devsecops-001/blob/main/docs/configuration.md)
- [Onboarding](https://github.com/sirhaffy/devsecops-001/blob/main/docs/onboarding.md)

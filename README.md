# aws-network-ecs-terraform
Provision secure, modular cloud infrastructure with remote state and automated PR validation.

## Security Guardrails Implemented
- **Authentication:** OIDC short-lived federation (zero static cloud credentials)
- **Secret Detection:** Pre-commit hooks + Gitleaks in CI
- **Policy & Vulnerability Scanning:** Checkov/Trivy checks blocking critical misconfigurations and CVEs
- **Least Privilege:** Scoped IAM roles, non-root containers, and default-deny network policies

## Repository Layout
<Brief tree explaining where IaC modules, workflows, tests, and runbooks live.>

## Quickstart (Local / Sandbox)
1. Copy `terraform-dev.tfvars` to `terraform.tfvars` (or `.env.example` to `.env`).
2. Run validation locally.
3. Deploy / test.
4. Teardown to avoid ongoing cloud costs.

## Trade-offs & Future Improvements
- single NAT gateway in dev to save cost vs. multi-AZ NAT in prod.

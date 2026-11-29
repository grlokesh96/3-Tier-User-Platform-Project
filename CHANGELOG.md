# Changelog

All notable changes to the 3-Tier User Platform will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Project governance and maintenance documentation (GOVERNANCE.md, MAINTAINERS.md, CODEOWNERS)
- Security policy (SECURITY.md)
- Contribution guidelines (CONTRIBUTING.md)
- Code of conduct (CODE_OF_CONDUCT.md)
- Support and escalation process (SUPPORT.md)

## [1.0.0] - 2026-01-01

### Added
- Initial release of the 3-Tier User Platform
- React 17 presentation tier bundled with Webpack 5
- Express 4 application tier with MySQL 8 data tier
- Full CRUD API over the `users` table (`GET`, `POST`, `PUT`, `DELETE /api/users`)
- Parameterised SQL queries to prevent SQL injection
- Non-root container (`appuser`) built from `node:24-alpine`
- Dockerfile with multi-stage client build and static asset serving
- Kubernetes manifests for QA and prod environments (Deployment, Service, ALB Ingress)
- GitHub Actions CI/CD pipelines (`qa-cicd.yml`, `prod-cd.yaml`) with Gitleaks, Trivy, Checkov, SonarQube, and SBOM generation
- AWS EKS deployment via OIDC (no static access keys)
- Comprehensive README with architecture, API reference, and troubleshooting
- SonarQube configuration (`sonar-project.properties`)

### Security
- Gitleaks secret scanning on every pipeline run
- Trivy filesystem and image vulnerability scanning
- Checkov IaC misconfiguration scanning for Dockerfile and Kubernetes manifests

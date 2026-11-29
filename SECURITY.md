# Security Policy

## Supported Versions

The following versions of the 3-Tier User Platform are currently supported with security updates:

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

We take the security of the 3-Tier User Platform seriously. If you believe you have found a security vulnerability, please report it to us as described below.

### Please do not report security vulnerabilities through public GitHub issues.

Instead, please send your report to the maintainers. Include as much of the following information as you can to help us investigate:

- Type of issue (e.g. SQL injection, cross-site scripting, hardcoded secret, insecure dependency)
- Full paths of affected source files
- Steps to reproduce the issue
- Proof-of-concept or exploit code (if available)
- Impact of the issue, including how an attacker might exploit it

### What to expect

- We will acknowledge receipt of your report within 48 hours.
- We will send you an initial assessment within 5 business days.
- We will keep you informed of the progress toward a fix and public disclosure.
- If the issue is confirmed, we will release a patch as soon as possible and credit you in the release notes (unless you prefer to remain anonymous).

### Scope

In-scope components:
- `server/` — Express application tier
- `client/` — React presentation tier
- `k8-manifests/` — Kubernetes deployment manifests
- `.github/workflows/` — CI/CD pipelines
- `Dockerfile` — Container image build

Out of scope:
- Issues in third-party dependencies that are already patched by their maintainers
- Issues requiring physical access to the host or cluster
- Self-hosted MySQL instances you operate yourself

### Safe harbour

Anyone acting in good faith to disclose a vulnerability to us will not face legal action from us, provided they:
- Make a good-faith effort to avoid privacy violations, damage to data, and interruption of services
- Do not access or modify data that does not belong to them
- Do not exploit the vulnerability for any purpose beyond demonstrating the issue
- Report the vulnerability to us before any public disclosure

## Security measures already in place

- Parameterised SQL queries throughout `server/` to prevent SQL injection
- Non-root container user (`appuser`) in the `Dockerfile`
- GitHub Actions pipeline runs Gitleaks, Trivy, Checkov, and SonarQube scans on every build
- SPDX SBOMs generated for source and image on every build
- AWS access via OIDC — no static access keys stored in the repository
- Secrets managed through Kubernetes Secrets (`mysql-secret`) and GitHub Secrets

## Disclosure timeline

Once a report is confirmed, we aim to follow this timeline:

| Milestone | Target |
| --------- | ------ |
| Initial acknowledgment | 48 hours |
| Initial assessment | 5 business days |
| Fix developed and tested | 14 days (best effort) |
| Public release and credit | After patch is released |

# Support

## How to get help

If you have questions about using or deploying the 3-Tier User Platform, please use the following channels in order:

1. **Read the documentation** — Start with the [README](README.md), which covers architecture, setup, API reference, Kubernetes deployment, and troubleshooting.
2. **Search existing issues** — Check [open and closed issues](https://github.com/grlokesh96/3-Tier-User-Platform-Project/issues) to see if your question has already been answered.
3. **Open a new issue** — If you still need help, open a new issue using the appropriate issue template. Include:
   - Your environment (Node version, Docker version, Kubernetes provider)
   - Steps to reproduce
   - Expected vs actual behaviour
   - Relevant logs or error output
4. **Security issues** — Do NOT open a public issue for security vulnerabilities. See [SECURITY.md](SECURITY.md) for our private disclosure process.

## Escalation process

| Tier | Who | When | Response target |
| ---- | --- | ---- | --------------- |
| 1 | Community / maintainers via GitHub issues | General questions and bugs | Within 3 business days |
| 2 | Assigned maintainer (see CODEOWNERS / MAINTAINERS.md) | Regressions, blocked deployments | Within 1 business day |
| 3 | Project lead / security contact | Security incidents, production outages | Within 24 hours |

## What we can help with

- Installation and local development setup
- Docker build and image publishing
- Kubernetes manifest configuration for EKS
- CI/CD pipeline failures
- API usage and database schema questions

## What we cannot help with

- Issues with your own MySQL hosting or AWS account configuration
- Debugging third-party dependencies not pinned in this repository
- Custom feature development on request (contributions welcome instead — see CONTRIBUTING.md)

## Response times

Response times are best-effort and depend on maintainer availability. Urgent production issues should reference the escalation tiers above.

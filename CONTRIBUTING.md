# Contributing to the 3-Tier User Platform

Thank you for your interest in contributing! This document outlines how to get started.

## How to contribute

### 1. Find something to work on

- Look at the open [issues](https://github.com/grlokesh96/3-Tier-User-Platform-Project/issues) — issues labelled `good first issue` are a great place to start.
- If you have a new idea, open an issue first to discuss it before writing code.

### 2. Set up your development environment

```bash
# Clone the repository
git clone https://github.com/grlokesh96/3-Tier-User-Platform-Project.git
cd 3-Tier-User-Platform-Project

# Server (Node.js 18+, MySQL 8)
cd server && npm install && cd ..

# Client
cd client && npm install && cd ..
```

Start MySQL, then run `npm start` in `server/` and `npm start` in `client/`. See the [Local Development](README.md#local-development) section of the README for full instructions.

### 3. Make your changes

1. Create a new branch from `main`:
   ```bash
   git checkout -b my-feature
   ```
2. Make your changes.
3. Add or update tests where applicable.
4. Run linting and any available checks.
5. Commit with a clear message:
   ```bash
   git commit -m "feat: add user search to API"
   ```

### 4. Submit a pull request

1. Push your branch:
   ```bash
   git push origin my-feature
   ```
2. Open a [pull request](https://github.com/grlokesh96/3-Tier-User-Platform-Project/pulls) against `main`.
3. Fill out the pull request template and describe what changed and why.
4. A maintainer will review your PR. Be prepared to make changes based on feedback.

## Pull request guidelines

- Keep PRs small and focused on a single change.
- Link the related issue in the PR description (e.g. `Closes #123`).
- Update documentation (README, code comments) when user-facing behaviour changes.
- All CI checks (lint, tests, security scans) should pass before merging.
- PRs require at least one maintainer approval.

## Code style

- Follow the existing style in `server/` and `client/`.
- Use parameterised queries for all database access — never string-concatenate SQL.
- Keep secrets out of the repository; use environment variables.

## Code of conduct

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).

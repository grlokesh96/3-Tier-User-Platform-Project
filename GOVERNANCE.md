# Project Governance

## Purpose

This document describes how the 3-Tier User Platform project is governed, how decisions are made, and how the community can participate in steering the project.

## Project lead

The project is led by the repository owner, `@grlokesh96`, who has final authority over:

- Merging pull requests to `main`
- Releasing new versions
- Adding or removing maintainers
- Changing this governance document

## Decision-making model

Decisions are made by the project lead, informed by community discussion. The default process is:

1. An issue or pull request is opened to propose a change.
2. Maintainers and community members discuss the proposal in the issue/PR comments.
3. The project lead makes the final decision and communicates it on the issue/PR.

For significant changes (new major features, breaking changes, architectural changes), a design document or RFC-style issue should be created before implementation begins.

## Maintainers

Maintainers are contributors who have demonstrated sustained, high-quality contributions and are trusted to review code and triage issues. See [MAINTAINERS.md](MAINTAINERS.md) for the current list and onboarding process.

Maintainer responsibilities include:

- Reviewing pull requests and providing timely feedback
- Triaging issues and labelling them appropriately
- Helping new contributors get started
- Upholding the [Code of Conduct](CODE_OF_CONDUCT.md)

## Versioning

This project follows [Semantic Versioning](https://semver.org/):
- **Major** (x.0.0): Breaking changes
- **Minor** (0.x.0): New, backwards-compatible features
- **Patch** (0.0.x): Backwards-compatible bug fixes

Releases are tagged in Git and recorded in [CHANGELOG.md](CHANGELOG.md).

## Changing governance

Changes to this governance document require the project lead's approval. Propose changes via a pull request against `main`.

## Contact

Governance questions can be raised as a GitHub issue or directed to the project lead.

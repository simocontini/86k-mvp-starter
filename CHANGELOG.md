# Changelog

All notable changes to this project. Format: Keep a Changelog; versioning: SemVer.

## [Unreleased]

### Added
### Changed
- Framework pinned to the `v0.4.0` release commit (d3cbfd6): the bootstrap installs the shadcn web app and the 86k Admin UI components, and `86k-check specs` requires a spec with acceptance criteria before feature code. `docs/features/_template.md` is the spec template.
- The framework installs over HTTPS from the public repository on the `v0.4.0` tag; the lockfile pins commit d3cbfd6. The dependency is recorded in `.framework/approved-dependencies.json`.
### Fixed
### Removed
- CI deploy-key steps, the `FRAMEWORK_DEPLOY_KEY` secret requirement and `.github/ssh/github-known-hosts`: the framework repository is public.
### Security

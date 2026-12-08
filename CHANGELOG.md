# Changelog

All notable changes to this project. Format: Keep a Changelog; versioning: SemVer.

## [Unreleased]

### Added
- CI stays green in this template repository before the bootstrap: the job sets `FRAMEWORK_TEMPLATE_REPOSITORY` from `github.event.repository.is_template`, so the `project` gate accepts the missing `.framework/project.json` here and still requires it in products. A placeholder `test` script runs until `86k bootstrap` replaces it.
### Changed
- Framework pinned to `simocontini/Keel` main (cde2673), which brings the updated `bootstrap-mvp` skill. The skill makes the starter's baseline commit on `main`, then installs and commits the bootstrap on a branch before the checks. It reruns the checks after each fix and pushes `main` first when the remote is empty.
- Framework updated: `replit.md` now says the repository is already the project, and agents starting from an empty folder can run `npx --yes --package github:simocontini/Keel 86k new`. The README has ready prompts for both starts.
- Framework updated so the `bootstrap-mvp` skill always asks whether the user has a design system to load before the brand questions.
- Framework and template repositories renamed to `simocontini/Keel` and `simocontini/Keel-starter`: the dependency, approval, README links and the Claude Code marketplace source use the new names.
- First open for agents: the README has a section for AI agents (work in the project root, follow the `bootstrap-mvp` skill, ask every question, never copy components from the framework by hand), and `AGENTS.md` puts the bootstrap first with the skill's path.
- Framework pinned to the `v0.4.0` release commit (d3cbfd6): the bootstrap installs the shadcn web app and the 86k Admin UI components, and `86k-check specs` requires a spec with acceptance criteria before feature code. `docs/features/_template.md` is the spec template.
- The framework installs over HTTPS from the public repository on the `v0.4.0` tag; the lockfile pins commit d3cbfd6. The dependency is recorded in `.framework/approved-dependencies.json`.
### Fixed
### Removed
- CI deploy-key steps, the `FRAMEWORK_DEPLOY_KEY` secret requirement and `.github/ssh/github-known-hosts`: the framework repository is public.
### Security

# Changelog

Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows [Semantic Versioning](https://semver.org/). Breaking changes to workflow inputs or behaviour bump the major version.

## [1.1.4] - 2026-12-01

### Fixed

- `self-ci`: the secret scan and inline allow comment checks cover merge commits and files marked binary (e7addd3).

## [1.1.3] - 2026-12-01

### Changed

- `self-ci`: the inline allow comment check covers every commit, not only the current files (1fa2d6c).

## [1.1.2] - 2026-12-01

### Changed

- `self-ci`: gitleaks also fails when a file contains an inline allow comment, and when `git grep` itself fails (8d17e82).

## [1.1.1] - 2026-12-01

### Added

- Record of the `main` branch ruleset in `.github/rulesets/protect-main.json`, documented in the README (b710a83).
- `self-ci`: gitleaks and CodeQL (`actions`) jobs; gitleaks fails if the repo contains `.gitleaks.toml` or `.gitleaksignore` (7784bc1).

### Changed

- `main` ruleset record: gitleaks and CodeQL are required checks, CodeQL alerts (error level, or medium and higher security severity) block merges, and commits must be signed. Renovate commits in this repo are created by GitHub so they are signed (7784bc1).

## [1.1.0] - 2026-12-01

### Added

- `perf` reusable workflow: runs the caller's perf commands (bundle budget, Lighthouse CI, image budgets) after install, and uploads reports even when a gate fails. Inputs: `prepare-command`, `commands` (required), `artifact-path`, `artifact-name`, `timeout-minutes`.

## [1.0.2] - 2026-11-29

### Changed

- Renovate preset: nothing automerges (devDependency patch/minor did before).
- Renovate preset: PRs are created without Dashboard approval, except majors, which now require it.

## [1.0.1] - 2026-11-29

### Fixed

- Renovate preset: `engines` and `peerDependencies` are no longer pinned to exact versions.

## [1.0.0] - 2026-11-28

### Added

- `default.json` Renovate preset:
  - Weekly schedule; releases held 3 days (14 for majors); security fixes at any time after a 1-day hold, never automerged.
  - Pinned versions; Actions and Docker images pinned by digest.
  - Groups: nestjs, next+react, TS/lint tooling, test tooling, `@types`, docker, github-actions.
  - Only devDependency patch/minor updates automerge.
- Reusable workflows:
  - `quality`: setup, prepare, gate commands, Turbo cache.
  - `e2e`: api e2e and Playwright, with MongoDB-binary and browser caches and failure artifacts.
  - `security`: gitleaks on the full history, CodeQL that blocks error-level alerts (unknown rules fail closed), an audit command, and dependency review on PRs.
  - `docker`: smoke command, Trivy that blocks CRITICAL, image sizes with optional budgets.
- `self-ci`: actionlint, zizmor, SHA-pinning check, Renovate config validator.

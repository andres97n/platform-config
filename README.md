# platform-config

Shared Renovate policy and reusable GitHub Actions workflows for projects built on the
`multirepo-final` boilerplate (NestJS + Next.js, pnpm + Turborepo).

The workflows are **generic**: they set up Node and pnpm from the caller's `.nvmrc` and
`packageManager`, restore caches, then run commands the caller passes in. Project-specific
logic (module selection, env files, exception gates) lives in the calling repo's own scripts.

## Contents

| Path                               | What                                                                 |
| ---------------------------------- | -------------------------------------------------------------------- |
| `default.json`                     | Renovate preset                                                      |
| `.github/workflows/quality.yml`    | install, then gate commands (format, lint, typecheck, tests, build)  |
| `.github/workflows/e2e.yml`        | api e2e and Playwright, with MongoDB-binary and browser caches       |
| `.github/workflows/security.yml`   | gitleaks, CodeQL, dependency audit, dependency review (PRs)          |
| `.github/workflows/docker.yml`     | smoke test, Trivy (blocks CRITICAL), image sizes and budgets         |
| `.github/workflows/perf.yml`       | bundle and Lighthouse budgets, image budgets, report artifacts       |
| `.github/workflows/self-ci.yml`    | this repo's CI: actionlint, zizmor, SHA-pinning check, Renovate validator, gitleaks, CodeQL |
| `.github/rulesets/protect-main.json` | record of the ruleset that protects `main`                         |

## Renovate

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>andres97n/platform-config#v1"],
  "packageRules": []
}
```

Put project-only exceptions in `packageRules`. Never copy the preset's rules into a child.

Policy:

- Updates arrive weekly on Monday morning (America/Guayaquil), with lockfile maintenance in the same window.
- Releases are held for 3 days before Renovate proposes them, and majors for 14 days.
- Security fixes are exempt from the schedule: they arrive at any time, labelled `security`, after a 1-day hold (matching pnpm `minimumReleaseAge`). They never automerge.
- Installed versions are pinned exactly, and Actions and Docker images are pinned by digest. `engines` and `peerDependencies` stay as ranges.
- Related packages are grouped: nestjs, next+react, TS/lint tooling, test tooling, `@types`, docker images, github-actions.
- PRs are created without approval, except majors, which wait for a tick on the Dependency Dashboard.
- Nothing automerges: every update is merged by hand.

## Workflows

Call them from a job, pinned to a **full commit SHA** with the version as a comment:

```yaml
jobs:
  quality:
    uses: andres97n/platform-config/.github/workflows/quality.yml@<sha> # v1.0.0
    permissions:
      contents: read
    with:
      prepare-command: node scripts/ci-prepare.mjs
      commands: |
        pnpm format:check
        pnpm lint
        pnpm typecheck
        pnpm test:coverage
        pnpm build
```

Common inputs:

| Input             | Meaning                                                                         |
| ----------------- | ------------------------------------------------------------------------------- |
| `prepare-command` | Runs after setup. Default: `pnpm install --frozen-lockfile`. Empty skips it.    |
| `commands`        | Newline-separated commands, run in order, each in its own log group. The first failure fails the job. |
| `cache-key`       | Separates Turbo caches (and artifact names) of matrix callers.                  |
| `timeout-minutes` | Job timeout (default 30).                                                       |

Workflow-specific inputs:

- **e2e:** `playwright` (bool), `playwright-install-command`, `artifact-path` (uploaded on failure).
- **security:** `audit-command`, `codeql-languages`, `deny-licenses`.
  - The caller must grant `contents: read`, `actions: read` and `security-events: write`.
  - `dependency-review` runs only on `pull_request`.
- **docker:**
  - `smoke-command`: builds and checks the stack, leaving the images in the local daemon.
  - `scan-images`: space-separated names.
  - `image-budgets-mb`: JSON map of image to MB. Leave it empty to only report sizes.
- **perf:**
  - `commands` is required: the perf gates, for example `pnpm perf:bundle` and `pnpm perf:lhci`.
  - `artifact-path` (default `.lhci-reports`) and `artifact-name` (default `perf-reports`) are uploaded on every run, including failures.

Blocking rules:

| Tool              | Blocks on                                                    |
| ----------------- | ------------------------------------------------------------ |
| gitleaks          | any finding in the full git history                          |
| CodeQL            | an alert whose level is `error`                              |
| audit             | whatever `audit-command` fails on (default: high/critical prod advisories) |
| dependency review | new high/critical advisories or a denied license (GPL-3.0, AGPL-3.0) |
| Trivy             | CRITICAL vulnerabilities in a scanned image                  |
| image size        | an image over its budget, when `image-budgets-mb` is given  |

Security posture of every workflow:
- Top-level `permissions: {}`, with each job granting only what it needs.
- `persist-credentials: false` on checkout.
- Caller inputs reach the shell only through `env:`, never interpolated into `run:`.
- Every action and tool image is pinned by SHA or digest.
- `self-ci` enforces all of the above with actionlint, zizmor and a pinning check.

## Versioning and upgrades

- Releases are tagged `vX.Y.Z` (see `CHANGELOG.md`). A floating major tag (`v1`) is moved to each release in that line.
- Children pin workflows by **commit SHA** (`@<sha> # v1.2.0`) and the preset by major (`#v1`). Renovate's `github-actions` manager proposes SHA bumps as normal PRs, so every upgrade is reviewed and runs CI.
- A breaking change to inputs or behaviour needs a new major tag (`v2`). Children upgrade when they choose.

Release steps:

```bash
git tag -a v1.0.1 -m "v1.0.1" && git tag -f v1 v1.0.1
git push origin v1.0.1 && git push -f origin v1
```

## Branch protection

`main` takes changes only through pull requests. A pull request merges when:

- `lint workflows and preset`, `secrets (gitleaks)` and `static analysis (CodeQL)` pass on an up-to-date branch.
- CodeQL has no open error-level alert and no medium, high or critical security alert.
- gitleaks finds no secret. The repo may not contain `.gitleaks.toml`, `.gitleaksignore` or an inline allow comment anywhere in the history. The scan and these checks include merge commits and files marked binary.
- Every commit has a verified signature. Sign commits with an SSH key registered on GitHub as a signing key. Renovate commits are created and signed by GitHub (`platformCommit`).
- Review threads are resolved.

Force pushes and deletion are blocked. No one bypasses this. No approval is required while the repo has a single maintainer.

GitHub does not apply `.github/rulesets/protect-main.json` automatically. It is a record: import it under Settings > Rules > Rulesets, and update it when the live ruleset changes.

## Requirements for a caller

- `.nvmrc` and `packageManager` (pnpm) in the root `package.json`.
- An Ubuntu runner with Docker (GitHub-hosted `ubuntu-24.04`).
- This repo is public, so any repository can call the workflows and extend the preset.

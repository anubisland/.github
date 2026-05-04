# Consuming the release-hygiene gate

This guide is for engineering managers (EMs) and DevOps engineers maintaining a product project
under the `anubisland` GitHub organization. Wiring up the shared release-hygiene gate is two
lines of YAML.

## What the gate enforces

A release run **fails** (or is downgraded to a `warn` notice during rollout) when **any** of:

1. The release diff contains user-visible files (anything outside the chore/CI allow-list)
   **and** `CHANGELOG.md` is not part of the diff and its top heading is not already dated
   today (UTC).
2. The repo is missing one of: `README.md`, a `docs/` tree, a `docs/guides/` folder with at
   least one `*.md` guide.
3. `README.md` references local files that no longer exist, or its fenced `bash` / `sh` blocks
   do not pass `shellcheck -S warning`.

The chore/CI allow-list is intentionally permissive — `*.md` changes anywhere never trip the
changelog requirement, and pure `.github/`, `.gitignore`, `.editorconfig`, `.vscode/`, `.idea/`,
`docs/internal/`, `scripts/ci/` diffs are also exempt.

## Wiring it into a project

In your project's `.github/workflows/daily-release.yml` (or whatever workflow runs the
build/release):

```yaml
jobs:
  hygiene:
    uses: anubisland/.github/.github/workflows/release-hygiene-gate.yml@v1
    with:
      enforce: warn        # use 'warn' for the first 48 h after rollout, then flip to 'fail'
  build:
    needs: hygiene
    # ... your existing per-platform build/release jobs
```

Every other input has a sensible default — only override when your project is unusual.

## Customising for non-default layouts

| Input              | Default        | When to override                                                             |
| ------------------ | -------------- | ---------------------------------------------------------------------------- |
| `changelog-path`   | `CHANGELOG.md` | Flutter projects whose changelog lives in `pubspec.yaml`.                    |
| `docs-root`        | `docs`         | mkdocs projects rooted at `documentation/`.                                  |
| `guides-subdir`    | `guides`       | Repos that file user guides under `docs/manual/` or `docs/howto/`.           |
| `allow-list-extra` | (empty)        | Newline-separated extra regexes — e.g. `^vendor/` for vendored dependencies. |
| `enforce`          | `fail`         | Set to `warn` for the first 48 h after wiring the gate into a new project.   |

## Rollout protocol

1. Land in `warn` mode on each project so EMs see what the gate would have failed on.
2. Switch to `enforce: fail` once the warn run is clean for two consecutive releases.
3. Long-term, the daily release supervisor in [ANU-680] auto-opens a PR drafting a CHANGELOG
   entry from the commit log when a release lands without one — defence-in-depth so any miss
   here self-heals.

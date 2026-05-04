# Changelog

All notable changes to the `anubisland/.github` shared-workflows repo are recorded here.
This file is consumed by the `docs-changelog-gate` composite action — keep the most recent
release date as a heading near the top so the gate's `head -50` check finds it.

## 2026-05-04

- **release-hygiene-gate v1** — first publish of the reusable release-hygiene gate
  ([gate-spec from ANU-682](https://github.com/anubisland)).
  - Composite action `actions/docs-changelog-gate` enforces:
    1. CHANGELOG.md updated (or already dated today) on user-visible diffs,
    2. README.md, `docs/` tree, and at least one `docs/guides/*.md` guide present,
    3. README internal links resolve and fenced bash/sh blocks pass `shellcheck -S warning`.
  - Reusable workflow `.github/workflows/release-hygiene-gate.yml` lets projects
    consume the gate with `uses: anubisland/.github/.github/workflows/release-hygiene-gate.yml@v1`.
  - Self-test workflow exercises both pass and would-have-failed paths.

# Anubisland Shared Workflows

Organization-level shared GitHub Actions workflows, composite actions, and configuration.

## Reusable workflows

### release-hygiene-gate.yml

Two-line release-time check enforcing CHANGELOG, docs, and README hygiene.
Consume with `uses: anubisland/.github/.github/workflows/release-hygiene-gate.yml@v1`.
Full guide: [docs/guides/consume-release-hygiene-gate.md](docs/guides/consume-release-hygiene-gate.md).

### reusable-release-schedule.yml

Checks if enough time has elapsed since the last release and triggers the repo release workflow.
See [.github/workflows/reusable-release-schedule.yml](.github/workflows/reusable-release-schedule.yml).

### reusable-release-notify.yml

Generates a release summary notification in GitHub Actions step summary.
See [.github/workflows/reusable-release-notify.yml](.github/workflows/reusable-release-notify.yml).

## Composite actions

### actions/docs-changelog-gate

The implementation behind the release-hygiene gate. Most projects should consume the
reusable workflow above rather than the composite action directly.
See [actions/docs-changelog-gate/action.yml](actions/docs-changelog-gate/action.yml).

# Anubisland

Cross-cutting GitHub workflows, composite actions, and conventions shared across every
product project under the `anubisland` organization.

## Reusable building blocks

### Release hygiene gate (`@v1`)

Two-line release-time check that every project should consume:

```yaml
jobs:
  hygiene:
    uses: anubisland/.github/.github/workflows/release-hygiene-gate.yml@v1
    with:
      enforce: warn        # flip to 'fail' once your repo is clean
  build:
    needs: hygiene
    # ... your existing build/release jobs
```

The gate fails the release when the diff is user-visible but `CHANGELOG.md` was not updated,
when `README.md` or `docs/guides/*.md` is missing, or when `README.md` references files that
do not exist. Full guide: [`docs/guides/consume-release-hygiene-gate.md`](../docs/guides/consume-release-hygiene-gate.md).

### Release scheduling (`reusable-release-schedule.yml`)

Checks whether enough time has elapsed since the last release and triggers the per-repo
release workflow. See `.github/workflows/reusable-release-schedule.yml` for inputs.

### Release notification (`reusable-release-notify.yml`)

Renders a release summary into the GitHub Actions step summary so the daily release
supervisor and humans can scan it at a glance.

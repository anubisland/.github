# CI cost rules

Rules for adding or editing anything under `.github/workflows/` in this org.
They exist because CI spend here was created almost entirely by workflows that
looked individually reasonable — a macOS smoke build, a daily release, a
cross-platform matrix — whose billing behaviour nobody had checked.

The aim is not to make CI worse. It is to stop paying for signal nobody reads.

## Runner cost

| Runner | Multiplier | Notes |
| --- | --- | --- |
| `ubuntu-*` | 1x | the default choice |
| `windows-*` | 2x | |
| `macos-*` | **10x** | reserve for jobs that produce a shipped artifact |

Larger runners (`ubuntu-*-16`, `macos-*-large`/`xlarge`, `windows-11-arm`) have
**no free-tier allowance** — every minute bills from the first.

The plan's included minutes are shared and consumed with the multiplier applied,
so chatty Linux jobs can exhaust the allowance and push macOS minutes to full
rate. Cheap noise makes expensive jobs more expensive.

## Rules

1. **Public repos get free minutes and storage.** Cost is not a reason to object
   to a workflow in a public repo. Check visibility before optimising anything.

2. **Don't put `macos-*` or larger runners on every push.** Prefer
   `workflow_dispatch`, or a `v*` tag, or keep the branch trigger and add
   `paths-ignore` for docs.

3. **Before changing a trigger, check three things.** These have each caused real
   breakage:
   - Does the job *upload* (TestFlight, App Store Connect, Play)? If so,
     push-to-main may be the release mechanism, not a smoke check.
   - Does another workflow already own the tag path? Two workflows matching the
     same tag double-builds every release.
   - **A tag push is also a push event.** Any
     `github.event_name == 'push'` expression will treat your new tag trigger as
     a push — which can silently skip signing or upload.

4. **Audit crons.** A daily release rebuilds unchanged code and pays twice: once
   in minutes, again in artifact storage. Prefer tag- or dispatch-triggered
   releases; if you need a heartbeat, weekly and Linux-only.

5. **Full matrices belong on dispatch.** Make the matrix conditional rather than
   dropping platforms:

   ```yaml
   strategy:
     matrix:
       os: ${{ fromJSON(github.event_name == 'workflow_dispatch'
             && '["windows-latest","ubuntu-latest","macos-latest"]'
             || '["ubuntu-latest"]') }}
   runs-on: ${{ matrix.os }}
   ```

6. **Always set concurrency.** Nobody reads a superseded build.

   ```yaml
   concurrency:
     group: <name>-${{ github.ref }}
     cancel-in-progress: true
   ```

7. **Cap retention at the repo level, not per upload.** One call covers logs and
   every workflow, and overrides larger per-upload values. The default of 90 days
   is rarely what anyone wants:

   ```bash
   gh api -X PUT repos/<org>/<repo>/actions/permissions/artifact-and-log-retention -F days=14
   ```

8. **Purge artifacts, keep caches.** Artifacts are dead weight once nobody
   downloads them. Caches pay for themselves in saved minutes and self-evict
   after 7 idle days — deleting an active cache usually costs more than it saves.

9. **Never disable a security or paid product on your own initiative.** Report
   the cost and let the repo owner decide. `dependabot_alerts` and
   `dependabot_security_updates` are free and should stay on.

## Reviewing a workflow diff

1. Is the repo private? If public, cost is not an objection.
2. Any billable runner reachable from `push`/`pull_request`?
3. Any new `cron:`?
4. Is `concurrency` set with `cancel-in-progress`?
5. Does a matrix expand platforms on routine events?
6. Is the repo retention cap still 90 days?
7. After a trigger change: re-read every `github.event_name == 'push'` and
   `github.ref` expression, and confirm nothing now double-fires.

Say plainly when a change is cheap and fine. The point is to catch the
expensive-by-accident cases, not to add friction to ordinary work.

## For agents

Org members: the full version of this guide ships as a Claude Code skill,
`github-actions-cost-control`, in the private `anubisland/internal-standards`
repo. It adds a read-only audit script and the measurement traps that make spend
easy to misdiagnose. See that repo's `skills/README.md` to install it.

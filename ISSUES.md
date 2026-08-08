# ISSUES

Backlog and open work. Instruction docs ([AGENTS.md](AGENTS.md)) carry rules only;
anything "outstanding" or "future" lives here.

---

## Open

### spec-mapper PR gate — BLOCKED ON DUNCAN (2 decisions)
Raised 2026-08-07, still open 2026-08-09. `spec-mapper` has **no PR gate whatsoever**:
`gh api /repos/duncanjaffrey77-collab/spec-mapper/branches/main/protection` → **404**,
`/rulesets` → **`[]`**. PRs #725–#733 merged with nothing required. Duncan's commit
`9672b8a` names it: *"CI is not running; PR gate is ABSENT, not passing"* (spec-mapper
ISSUES #53). A green-looking PR there proves nothing was required.

**Decision 1 — gate design:**
- **Option A (recommended).** Delete `paths-ignore` from `on:`. Add a cheap `changes` job
  on the NUC that outputs `code=true|false`; gate the heavy jobs on it; add a final
  `ci-gate` job with `if: always()` that inspects `needs.*.result`. Make **only
  `ci-gate`** the required check. Single source of truth, cannot drift, still zero hosted
  minutes. Cost: docs pushes create a run entry instead of none ($0, just noisier).
- **Option B.** Keep `paths-ignore`; add a second workflow with identically-named jobs on
  the inverse paths that exits 0. Cheaper to write; two files must stay name-for-name in
  sync forever or the gate silently stops reporting.

**Decision 2 —** whether to enable branch protection on `main` at all. Without it the
workflow work is cosmetic: the gate still isn't *required*.

**THE TRAP — do not skip this.** Do **not** simply switch on required status checks
against the current config. Under `paths-ignore` a docs-only PR emits **zero** check runs,
and a required check that never reports sits **pending forever**, permanently blocking the
merge. That deadlocks every docs PR. Both options above exist specifically to avoid it.

Sequencing note: PR #733 already merged, so gate work branches off current `main`.

### Unblocked follow-ups from the 2026-08-07 Actions audit (none started)
Agreed in principle, no work begun:
1. **`fyForDate` has no unit test.** No `planner-effective-dates.test.ts` exists in
   `staff-management`, so the 1-July rollover and the "returns the year the FY ends"
   semantics are unpinned anywhere. PR #150's fix is a *wiring* assertion only — it does
   not test FY arithmetic. `fyForDate` is pure (no Prisma), so a real test can freeze or
   inject freely. This is the correct home for that coverage.
2. **Root `README.md:77`** recommends staff-management's dispatcher pattern for hosted
   fallback — the exact shape that incurs the 1-minute-per-run minimum. Flip it to the
   direct-`self-hosted` recommendation now that #733 proves it out.
3. **`route` job still present in `staff-management` and `Q-Call`.** Same waste, far
   smaller: ~2 and ~6 runs/month ≈ 8 minutes total. Low value in minutes; the point is
   not to leave a pattern live that we now document as wrong.
4. **spec-mapper serialises its CI.** One runner executes one job at a time, so its
   4-job workflow costs the *sum* of job times (~13m wall-clock for ~9m of work). This
   add-on is multi-tenant — registering a second entry for the same repo with the same
   labels (`haos-nuc-spec-mapper-2`) makes GitHub load-balance and the jobs genuinely
   parallelise. Costs one more registration token and some NUC RAM. spec-mapper is the
   highest-traffic repo (~450 runs/month), so it's the obvious candidate.

### Housekeeping noticed during the audit (not acted on)
- `C:\Users\dunca\GitHub\spec-mapper` is still checked out on the merged branch
  `ci/drop-hosted-route-job`; safe to `git checkout main` and delete.
- `staff-management` has ~10 stashes (`stash@{0}`–`stash@{9}`) and a pile of stale
  `claude/*` and `chit/*` local branches. Unrelated in-flight work — surfaced, untouched.
- `RUNNERS_READ_TOKEN` is now unused by `spec-mapper` but is **still required** by the
  other dispatcher repos. Do not revoke it.

### Multi-arch support (amd64-only today)
`github-runner/config.yaml` lists `amd64` only, and the Dockerfile hard-codes
`actions-runner-linux-x64-${VERSION}.tar.gz`. Supporting arm64 (e.g. Pi/HA Green) needs
both the `arch:` list and the tarball URL templated on `${BUILD_ARCH}`. Not currently a
priority — the canonical install is an amd64 NUC.

### Stale comments inside the launch script (found by 2026-08-04 docs audit; docs-only scope, not fixed)
Two comments in `github-runner/rootfs/etc/services.d/runner/run` no longer match the
code below them:
- The header (≈lines 8–10) still says the legacy single-runner fields are "honoured
  as a fallback when `runners:` is empty" — v3.0.0 removed that fallback; the script
  now exits fatally when the list is empty.
- The header's per-runner layout list (≈line 16) still shows `/data/_work/<name>/`
  as the job working directory — superseded by the v3.0.6 hybrid layout
  (`/work/<name>/` by default).
No behaviour change needed — fix both comments in the next code-touching release.

### SIGTERM trap installed only after the staggered spawn loop
The v3.0.4 graceful-shutdown `trap` is set *after* all runners have been spawned;
with N runners the staggered startup makes that window up to 5×(N−1) seconds. A Stop
arriving during that window is not forwarded gracefully — the same ungraceful-kill
mechanism the trap exists to prevent. Low likelihood (requires stopping immediately
after starting), and low cost to close: move the `trap` above the spawn loop
(`CHILD_PIDS` is already declared before it).

### Confirm root cause of "one random runner goes stale on every restart"
v3.0.4's SIGTERM trap + 5s startup stagger mitigate the symptom (and self-heal makes it
recoverable), but the underlying cause is still unconfirmed. Three live hypotheses —
parallel-reconnect race, ungraceful-shutdown credential lag, mid-flight token rotation —
are documented in AGENTS.md → "Known issues / sharp edges". Confirming which (if any) is
dominant would let us fix rather than mitigate.

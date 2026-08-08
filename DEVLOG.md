# DEVLOG

Dated work log. Newest entries at the top. See [AGENTS.md](AGENTS.md) for rules and the
live "Current State / Next Steps"; see [ISSUES.md](ISSUES.md) for the backlog.

---

## 2026-08-09 — Session handoff: Actions-minutes audit outcomes (cross-repo)

**Read this first if you are picking up a reset session.** The audit that started on
2026-08-07 spanned three repos. Everything dispatched has landed; two decisions are
parked with Duncan.

### Landed and verified

| Repo | Change | Evidence |
|---|---|---|
| `spec-mapper` | PR **#733** — deleted the `ubuntu-latest` `route` job; all four gate jobs target `[self-hosted, linux, x64, haos]` directly | Merged by Duncan 2026-08-07T22:21Z, merge commit `0b08606`. Verified live on `main` run `#31223533188`: `analyze_and_test`, `build_web`, `backend_test`, `verify_r2_acl` all on `haos-nuc-spec-mapper`; the only `UBUNTU` entries in `/timing` are the two **skipped** deploy jobs, which are not billed. |
| `staff-management` | PR **#150** — FY date-bomb test fix | Merged 2026-08-07T07:37Z. CI green on `master` again after being red since 2026-07-18. |
| this repo | `0c13418` — roster corrected to five runners | On `origin/main`. |

### The two findings behind it

1. **Hosted-minute burn was a ~4-second doorman.** The `route` / "Pick runner" job ran on
   `ubuntu-latest` and GitHub bills hosted jobs at a **1-minute minimum, rounded up**.
   spec-mapper: **446 runs in 30 days ≈ 446 billed minutes** for ~30 minutes of real
   compute, purely to decide to use the free runner. `claude-gmail-connector` was already
   doing it right — direct `self-hosted` targeting, no router, `billable: {}`.
   **Caveat, do not restate 446 as measured:** it is derived from GitHub's documented
   billing policy, not read from the ledger. `/timing` reports raw duration (3–6s), not
   the billed minimum, so it *understates* short jobs. Reading real numbers needs the
   `user` OAuth scope (`gh auth refresh -h github.com -s user`, interactive) or the
   dashboard at https://github.com/settings/billing/usage.

2. **staff-management's red CI was a date bomb, not a regression.** The test hard-coded
   `const FY = 2026`; production derives `asOfFy` from the clock
   (`wau-snapshot.ts:76` → `opts.asOfFy ?? fyForDate(now)`), and the AU FY rolled to 2027
   on 2026-07-01. It hid for three weeks because every commit since was docs-only and
   `paths-ignore` correctly skipped CI. Fixed by deriving from `fyForDate`, **not** by
   bumping the literal (which would re-arm it for 2027-07-01).

   **A frozen clock (`vi.setSystemTime`) is structurally impossible here** — the rows the
   test needs are `@default(now())` and Prisma evaluates `now()` in the Rust query engine,
   which vitest's fake timers cannot reach. Proven with a probe: JS frozen to 2026-03-15
   while Prisma stamped 2026-08-07. The rationale is inline in the test so nobody retries
   it.

### Parked with Duncan — the reason this is a handoff, not a wrap-up

`spec-mapper` has **no PR gate at all**: `/branches/main/protection` → 404 and
`/rulesets` → `[]`, re-verified 2026-08-09. Duncan's own commit `9672b8a` named it —
*"CI is not running; PR gate is ABSENT, not passing"* (spec-mapper ISSUES #53). Details
and the two options are in [ISSUES.md](ISSUES.md); **do not act on them without his
answer.**

**Why:** the audit's minute-saving work is done; what remains changes repo policy, which
is his call, not an agent default.

**Next:** wait for the A/B + branch-protection answer. Unblocked follow-ups are listed in
ISSUES.md and none are started.

---

## 2026-08-07 — Fifth runner documented; zero-hosted-minutes routing pattern recorded

**What:** A GitHub Actions minutes audit turned up a **fifth** live runner this repo's
docs never mentioned: `haos-nuc-gmail-connector` on
`duncanjaffrey77-collab/claude-gmail-connector`. All five verified `status=online` via
`gh api /repos/<owner>/<repo>/actions/runners`. Docs-only changes:
- [AGENTS.md](AGENTS.md) "Current State": "Four runners live (…)" → five, pointing at a
  new roster section instead of inlining the list.
- [AGENTS.md](AGENTS.md): new **Live runner roster** section (before the state model)
  with the full name/repo/labels table, plus a label-divergence warning —
  `haos-nuc-gmail-connector` uses **`gmail-connector`**, not `haos`, so a `runs-on:`
  copied from a sibling repo queues indefinitely there. Added a **zero hosted minutes**
  subsection: gmail-connector targets `self-hosted` labels directly with no
  `ubuntu-latest` router job and bills nothing (`/actions/runs/<id>/timing` →
  `billable: {}`), while every other repo pays a 1-minute hosted minimum for a
  ~4-second "Pick runner" gate. Recorded as the pattern new repos should copy.
- Key Decisions: dated entry for the roster correction.
- Checked both READMEs and ISSUES.md — neither README states a roster count (they are
  generic install/ops guides with example configs), so nothing stale there. The run
  script's "3 runners" comment and AGENTS.md's "three then-configured runners" are
  historical/illustrative, not roster claims — left alone. No code touched, no
  `version:` bump (docs-only, no add-on release needed).

**Why:** the roster had drifted since the 2026-05-24 four-runner snapshot, and the
minutes audit made the divergence load-bearing: label sets are no longer uniform across
runners, and the cheapest CI routing shape was undocumented.

**Next:** none. Consider migrating the other four repos off their `ubuntu-latest` gate
jobs to eliminate the per-run 1-minute minimum — those repos' own backlogs, not this one.

## 2026-08-04 — Documentation audit: re-sync user-facing docs with v3.0.6/v3.0.7 reality

**What:** Full docs audit against the run script, Dockerfile, config.yaml, build.yaml,
and git history (latest tag v3.0.7 = config.yaml `version:` — consistent). Drift found
and fixed:
- [github-runner/README.md](github-runner/README.md) (in-UI tab): still documented the
  v1.x legacy fields as working and their removal as future ("will be removed in
  v3.0.0" — v3.0.0 shipped long ago); still described the job work dir as
  `/data/_work/<name>/` (superseded by the v3.0.6 hybrid layout: `/work/<name>/`
  ephemeral + `/data/cache/` persistent); disk-usage troubleshooting row pointed at
  the old path. All rewritten. Added the v3.0.7 name/repo validation rules to the
  field table.
- [github-runner/translations/en.yaml](github-runner/translations/en.yaml):
  `workdir_base` help text claimed the work dir lives under /data and persists across
  restarts — inverted since v3.0.6. Rewritten. Schema-key parity with config.yaml
  verified (both keys present, no orphans either direction).
- [README.md](README.md) (root): same `/data/_work` drift in the config example,
  options table, and troubleshooting; repository-layout tree was missing AGENTS.md,
  DEVLOG.md, ISSUES.md, and docs/archive/. Fixed; added v3.0.7 validation notes.
- [AGENTS.md](AGENTS.md): layout tree was missing `.gitattributes` and
  `docs/archive/` — added. Everything else verified accurate against the run script:
  state-model table (all paths + env vars), 4-step boot sequence, self-heal trigger
  patterns + 3-attempt cap, `GRACEFUL_TIMEOUT=25`, `STAGGER_SECONDS=5`, v3.0.7
  validation regexes, runner binary pin 2.334.0, amd64-only targeting, version
  history.
- Verified accurate, untouched: DEVLOG (the 2026-07-18 entry's "lines 285–369" ref
  still brackets the stagger + trap code), ISSUES, repository.yaml (URL matches
  `git remote get-url origin`), CLAUDE.md pointer, run-script git mode 100755, all
  relative links, and the external staff-management ci.yml link.
- Logged to [ISSUES.md](ISSUES.md) (docs-only scope — code untouched): two stale
  comments in the run script header (legacy-fallback claim; `/data/_work` layout
  line) and the trap-installed-after-spawn-loop startup-shutdown gap.

**Why:** Duncan: "ensure all documention is upto date and correct." The v3.0.0
legacy-field removal and v3.0.6 layout change had never been propagated to the
user-facing docs.

**Next:** none for docs. The run-script comment fixes ride along with the next
code-touching release.

## 2026-07-18 — Governance migration to the 2026-07-18 standard

**What:** Migrated this repo's instruction docs to the new governance standard.
- Moved all project rules + reference from `CLAUDE.md` into a new [AGENTS.md](AGENTS.md);
  `CLAUDE.md` now contains exactly `@AGENTS.md`.
- Added the standard 6-line header (what/git-mode/deploy+verify/log) and the
  context-durability operating protocol (session-start log read + restate, frequent
  commits, dated log entries, live Current State / Next Steps).
- Added the "Parallel work" section: parallel tasks run as background agents; the
  spawn-chit system is retired as of today. (No chit files or `[chit/…]` machinery
  existed in this repo — the chit/auto-mode-classifier boilerplate lived only in the
  global `~/.claude/CLAUDE.md`, replaced separately today. Nothing to delete here.)
- Created this DEVLOG.md and [ISSUES.md](ISSUES.md); moved backlog items (multi-arch
  support; stale-runner root-cause investigation) out of the instruction doc into ISSUES.
- Created `docs/archive/` scaffold per the migration playbook. Nothing needed archiving —
  this repo had no superseded chit-era or duplicated docs.

**Contradiction fixed:** the old CLAUDE.md listed the SIGTERM shutdown trap and the
startup stagger as unimplemented "likely fix candidates" for the stale-runner issue, but
`git log` (v3.0.4) and the run script (lines 285–369) show both were implemented. Kept
the newer state: documented them as shipped in v3.0.4, and demoted the root-cause
hypotheses to an open investigation tracked in ISSUES.md.

**Why:** align with the 2026-07-18 Master Agent standard (rules in AGENTS.md, CLAUDE.md
as a pointer, backlogs separated, durable session context).

**Next:** none outstanding. Backlog in ISSUES.md.

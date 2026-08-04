# DEVLOG

Dated work log. Newest entries at the top. See [AGENTS.md](AGENTS.md) for rules and the
live "Current State / Next Steps"; see [ISSUES.md](ISSUES.md) for the backlog.

---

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

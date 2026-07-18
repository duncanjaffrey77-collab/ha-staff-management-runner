# DEVLOG

Dated work log. Newest entries at the top. See [AGENTS.md](AGENTS.md) for rules and the
live "Current State / Next Steps"; see [ISSUES.md](ISSUES.md) for the backlog.

---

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

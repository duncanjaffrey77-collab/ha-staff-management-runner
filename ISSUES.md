# ISSUES

Backlog and open work. Instruction docs ([AGENTS.md](AGENTS.md)) carry rules only;
anything "outstanding" or "future" lives here.

---

## Open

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

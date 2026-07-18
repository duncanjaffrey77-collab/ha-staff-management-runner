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

### Confirm root cause of "one random runner goes stale on every restart"
v3.0.4's SIGTERM trap + 5s startup stagger mitigate the symptom (and self-heal makes it
recoverable), but the underlying cause is still unconfirmed. Three live hypotheses —
parallel-reconnect race, ungraceful-shutdown credential lag, mid-flight token rotation —
are documented in AGENTS.md → "Known issues / sharp edges". Confirming which (if any) is
dominant would let us fix rather than mitigate.

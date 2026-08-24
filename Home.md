# LogScope Wiki

**Current release:** [`v2.13.3`](https://github.com/AntonyCyriac/logscope/releases/tag/v2.13.3) — Run Comparison (Wave 4)

Evidence-centric investigation platform — CLI, desktop, and web. This wiki is a **quick hub**; canonical versioned docs live in the [repository](https://github.com/AntonyCyriac/logscope/tree/master/docs).

---

## Quick links

| Topic | Link |
|-------|------|
| Install (binaries) | [GitHub Releases](https://github.com/AntonyCyriac/logscope/releases/latest) |
| Changelog | [CHANGELOG.md](https://github.com/AntonyCyriac/logscope/blob/master/CHANGELOG.md) |
| User manual | [docs/handbook/USER_MANUAL.md](https://github.com/AntonyCyriac/logscope/blob/master/docs/handbook/USER_MANUAL.md) |
| CLI reference | [docs/handbook/CLI_REFERENCE.md](https://github.com/AntonyCyriac/logscope/blob/master/docs/handbook/CLI_REFERENCE.md) |
| Release notes (v2.13.3) | [v2.13.3-RELEASE-NOTES.md](https://github.com/AntonyCyriac/logscope/blob/master/docs/release/v2.13.3-RELEASE-NOTES.md) |
| Roadmap | [docs/ROADMAP.md](https://github.com/AntonyCyriac/logscope/blob/master/docs/ROADMAP.md) |

---

## CLI quick start

```bash
logscope analyze samples/sample.log
logscope investigate samples/sample.log --level error
logscope compare baseline.log candidate.log --format json   # v2.13.3+
```

See [Compare two runs](Compare-two-runs) for baseline/candidate workflow.

---

## Surfaces

| Surface | Binary | Notes |
|---------|--------|-------|
| CLI | `logscope` | Automation, CI, power users |
| Desktop | `logscope-desktop` | Qt GUI — investigations, timeline, crash |
| Web | `logscope-web` | REST API + browser SPA |

---

## H0 integrity waves (shipped)

```text
v2.13.0  Index + plugin trust
v2.13.1  Query trust
v2.13.2  Ingestion integrity (file/instance identity)
v2.13.3  Run comparison (baseline vs candidate)
```

---

## Contributing

Docs and code changes go through the public repo — see [AGENTS.md](https://github.com/AntonyCyriac/logscope/blob/master/AGENTS.md) and [Developer Setup](https://github.com/AntonyCyriac/logscope/blob/master/docs/handbook/DEVELOPER_SETUP.md).

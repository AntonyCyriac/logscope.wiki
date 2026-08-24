# Compare two runs

**Since `v2.13.3`** — [`logscope compare`](https://github.com/AntonyCyriac/logscope/blob/master/docs/handbook/CLI_REFERENCE.md#compare)

Compare a **baseline** (known-good / before) against a **candidate** (failing / after) on normalized error signatures.

## Command

```bash
logscope compare <baseline> <candidate> [--format text|json] [--no-recursive]
```

Both paths use the same discovery + analysis pipeline as `analyze` (ADR-013 identity).

## Example

```bash
logscope compare fixtures/good.log fixtures/bad.log --format json
```

## JSON output (summary)

| Field | Meaning |
|-------|---------|
| `comparable` | `false` when runs cannot be aligned |
| `onlyInBaseline` | Signatures present in baseline only (vanished in candidate — **non-event**) |
| `onlyInCandidate` | New signatures in candidate |
| `countDeltas` | Same signature, different counts |

## Exit codes

| Code | Meaning |
|------|--------|
| `0` | Comparable diff produced |
| `1` | Invalid args / unsupported path |
| `2` | Incomparable (e.g. no instance overlap, indeterminate baseline) |

## Scope (v2.13.3)

- Aligns on `instanceKey` + `sourceFileRelative` — **not** stream line numbers
- Compares **error-level** signatures (same normalization as clustering)
- Does **not** include full-text line diff, trigger ranking, or config diff

Full design: [ADR-014](https://github.com/AntonyCyriac/logscope/blob/master/docs/architecture/decisions/ADR-014-Evidence-Run-Comparison.md) · scenarios: [V213Z](https://github.com/AntonyCyriac/logscope/blob/master/docs/planning/V213Z-RUN-COMPARISON-SCENARIOS.md)

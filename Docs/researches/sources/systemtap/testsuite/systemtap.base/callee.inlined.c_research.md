# Research: sources/systemtap/testsuite/systemtap.base/callee.inlined.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/callee.inlined.c`
- Inline-heavy fixture intended to produce nested inline instances (`bar -> foo -> baz`).
- Important symbols: always-inline `baz`, `foo`, `bar`, and `main`.
- Integration role: tests how probes/listing/callee logic handles inline call site attribution.
- Risks/study notes: comment admits GCC may still choose unexpectedly; always-inline is only a strong hint.

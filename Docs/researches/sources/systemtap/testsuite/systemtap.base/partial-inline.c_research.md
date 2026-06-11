# Research: sources/systemtap/testsuite/systemtap.base/partial-inline.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/partial-inline.c`
- Function `foo` with branch-specific locals, one branch large enough to discourage full inlining, plus a volatile increment macro storm.
- Integration role: tests partially inlined or selectively optimized debug scopes/locals.
- Risks/study notes: macros `V1/V2` intentionally bloat one branch; `abort()` in `main` encodes a simple sanity check.

# Research: sources/systemtap/testsuite/systemtap.base/ptridx.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/ptridx.c`
- Pointer-indexing fixture with labeled statement in callee and caller.
- Important symbols: `foo(int *p)`, `p[0]`, `p[1]`, local array `a[] = {17,23}`.
- Integration role: tests pointer indexing and argument/value reconstruction at labeled points.
- No notable risks.

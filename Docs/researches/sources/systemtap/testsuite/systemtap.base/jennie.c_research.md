# Research: sources/systemtap/testsuite/systemtap.base/jennie.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/jennie.c`
- Recursive `main` fixture.
- Integration role: simple target for recursion/backtrace/probe reentry tests.
- Risk/study note: recursion depth depends on `argc`; with normal execution it terminates quickly.

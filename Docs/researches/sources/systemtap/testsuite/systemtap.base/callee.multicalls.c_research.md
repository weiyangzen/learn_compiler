# Research: sources/systemtap/testsuite/systemtap.base/callee.multicalls.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/callee.multicalls.c`
- Non-inline call graph where `foo` is invoked multiple times directly and via `bar`.
- Integration role: tests distinguishing multiple call sites/call paths to the same function.
- Study note: `noinline` ensures concrete frames.

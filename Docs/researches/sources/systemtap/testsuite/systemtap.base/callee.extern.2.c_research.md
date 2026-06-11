# Research: sources/systemtap/testsuite/systemtap.base/callee.extern.2.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/callee.extern.2.c`
- One half of a two-file optimized-call fixture; defines `foo` and calls external `bar`.
- Integration role: tests callee resolution across translation units under `-g -O`.
- Study note: local variable transformations give optimizer something to work with while preserving debug interest.

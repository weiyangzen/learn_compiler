# Research: sources/systemtap/testsuite/systemtap.base/callee.extern.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/callee.extern.c`
- Companion TU defining `bar`, declaring external `foo`, and calling it from `main`.
- Integration role: completes the cross-file optimized call chain for callee-tracking tests.
- Risks/study notes: comments explicitly require debug+optimization builds.

# Research: sources/systemtap/testsuite/systemtap.base/callee.reloc.lib.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/callee.reloc.lib.c`
- Library half defining `foo` and helper `bar`.
- Integration role: provides real callee targets for relocation-based probe tests from `callee.reloc.c`.
- Study note: `bar` is `noinline`, preserving a two-step call chain.

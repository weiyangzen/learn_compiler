# Research: sources/systemtap/testsuite/systemtap.base/callee.reloc.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/callee.reloc.c`
- Main executable half of a relocatable/library call test.
- Important symbols: external `foo`, `main`.
- Integration role: likely paired with a shared object to test callee resolution through relocations/PLT.
- Very small; all interest is linkage behavior.

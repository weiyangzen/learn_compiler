# Research: sources/systemtap/testsuite/systemtap.base/inlinedvars.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/inlinedvars.c`
- Inline-variable fixture with inline functions `m`, `call`, `call2` and an internal inline asm label.
- Important symbols: `inlined_label`, volatile locals `p_name/p_i/p_j`, and direct `m("main", ...)` call from `main`.
- Integration role: tests debug visibility of inlined locals and labels across multiple inline instances.
- Risks/study notes: comment explains the volatile/asm trick to keep labels and variables materialized in DWARF.

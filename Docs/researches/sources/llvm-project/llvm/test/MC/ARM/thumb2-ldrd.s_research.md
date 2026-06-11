# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2-ldrd.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-ldrd.s`
Purpose: regression test that `ldrd` destination registers must differ. The same error is asserted across plain, post-indexed, and writeback forms. Risk: easy matcher regression because all forms share the same semantic check.

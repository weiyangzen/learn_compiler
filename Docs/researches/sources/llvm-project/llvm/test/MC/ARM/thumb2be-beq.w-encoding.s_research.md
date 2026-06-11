# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2be-beq.w-encoding.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2be-beq.w-encoding.s`
Purpose: big-/little-endian comparison for conditional branch fixup layout (`fixup_t2_condbranch`). It is the conditional counterpart to the prior `b.w` test. Risk: byte-order regressions here may not show up in textual assembly, only in object bytes.

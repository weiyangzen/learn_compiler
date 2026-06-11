# Research: sources/llvm-project/llvm/test/MC/ARM/modified-immediate-fixup-error.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/modified-immediate-fixup-error.s`
Purpose: negative test for ARM modified-immediate fixups that cannot encode a section difference as an immediate. Important symbols are `L1`, `L2`, aligned data layout, and `add r0, r0, #(L1 - L2)`. Integration role is late immediate encoding validation for relocatable expressions.

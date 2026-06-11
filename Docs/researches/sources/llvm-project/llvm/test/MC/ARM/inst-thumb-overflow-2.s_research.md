# Research: sources/llvm-project/llvm/test/MC/ARM/inst-thumb-overflow-2.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/inst-thumb-overflow-2.s`
Purpose: negative test that `.inst.w` rejects values too large for 32-bit Thumb raw emission. Important symbol is `.inst.w 1 << 32`. Integration role is range enforcement specific to wide Thumb raw instructions.

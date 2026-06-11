# Research: sources/llvm-project/llvm/test/MC/ARM/inst-thumb-overflow.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/inst-thumb-overflow.s`
Purpose: negative test that `.inst.n` rejects a value too large for 16-bit Thumb and suggests `.inst.w` instead. Important symbol is `.inst.n 1 << 31`. Integration role is user guidance plus narrow-width range enforcement.

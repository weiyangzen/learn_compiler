# Research: sources/llvm-project/llvm/test/MC/ARM/inst-overflow.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/inst-overflow.s`
Purpose: negative test that `.inst` rejects a 32-bit overflow (`1 << 32`) in ARM mode. Important symbols are function `constant_overflow` and the single overflowing directive. Integration role is constant-range checking for raw ARM instruction emission; simple but ABI-relevant because overflow would silently truncate bits.

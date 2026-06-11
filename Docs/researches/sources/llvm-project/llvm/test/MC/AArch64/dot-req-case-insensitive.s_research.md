# Research: sources/llvm-project/llvm/test/MC/AArch64/dot-req-case-insensitive.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/dot-req-case-insensitive.s`
Purpose: ensures register aliases created with `.req` are case-insensitive on use and `.unreq`. Important symbols are alias `OBJECT` for `x2`/`w5`; integration is alias table lookup, with risk that creation and deletion normalize case differently.

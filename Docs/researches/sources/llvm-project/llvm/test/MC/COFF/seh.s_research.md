# Research: sources/llvm-project/llvm/test/MC/COFF/seh.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/seh.s`
Purpose: core SEH directive test for x64 COFF, covering pushframe, stackalloc, saved GPR/XMM, setframe, chained records, small functions, and split prologs. Important symbols are `func`, `smallFunc`, `split_prolog`; integration is the main SEH assembler pipeline, with risk around unwind-code ordering, relocation counts, and chained runtime-function descriptors.

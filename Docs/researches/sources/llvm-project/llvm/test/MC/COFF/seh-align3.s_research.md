# Research: sources/llvm-project/llvm/test/MC/COFF/seh-align3.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/seh-align3.s`
Purpose: checks SEH unwind-data layout when there are two unwind codes and dual handler flags. Important directives are two `.seh_pushreg`s and `.seh_handler __C_specific_handler, @except, @unwind`; integration is flag packing and no-padding case for an even unwind-code count.

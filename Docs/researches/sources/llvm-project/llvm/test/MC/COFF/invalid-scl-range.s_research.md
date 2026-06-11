# Research: sources/llvm-project/llvm/test/MC/COFF/invalid-scl-range.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/invalid-scl-range.s`
Purpose: checks range validation for `.scl` storage-class values inside a `.def`. Important directives are `.scl 1337` and `.scl 9001`; integration is COFF symbol metadata validation, with study note that this is numeric-range enforcement rather than contextual misuse.

# Research: sources/llvm-project/llvm/test/MC/COFF/weak-comdat.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/weak-comdat.s`
Purpose: regression for weak symbols that are also COMDAT leaders. Important symbols are weak `func` in `.text$func,"xr",one_only,func` and `.weak.func.default`; integration is weak-default generation without breaking COMDAT ownership, with risk around leaving the weak symbol defined instead of undefined-weak.

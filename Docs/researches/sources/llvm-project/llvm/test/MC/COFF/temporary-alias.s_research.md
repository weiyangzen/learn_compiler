# Research: sources/llvm-project/llvm/test/MC/COFF/temporary-alias.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/temporary-alias.s`
Purpose: checks relocations through temporary aliases to `.rdata` labels. Important symbols are `L_sym1/2` and `L_alias1/2`; integration is alias resolution for temporary/local symbols, with risk around losing relocation target section or offset when alias names are non-global.

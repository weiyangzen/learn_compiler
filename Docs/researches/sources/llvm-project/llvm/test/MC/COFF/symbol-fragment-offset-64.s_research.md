# Research: sources/llvm-project/llvm/test/MC/COFF/symbol-fragment-offset-64.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/symbol-fragment-offset-64.s`
Purpose: regression that multiple pointers into one `.data` fragment produce correct AMD64 relocations and offsets. Important pieces are `_main`, `.L_.str0/.str1/.str2`, three `movl $.L_.str*` sites, and full section/symbol checks; integration is fragment offset accounting in relocation emission, with risk around later data in the same fragment all resolving to the first label.

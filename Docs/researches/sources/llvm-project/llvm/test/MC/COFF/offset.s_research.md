# Research: sources/llvm-project/llvm/test/MC/COFF/offset.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/offset.s`
Purpose: validates symbol aliases to a section symbol plus offset (`test1_zed = test1_foo + 1`). Integration is COFF symbol-table value/section recording for offsetted globals, with risk around collapsing the alias into an absolute instead of section-relative symbol.

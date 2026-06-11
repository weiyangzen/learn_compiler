# Research: sources/llvm-project/llvm/test/MC/COFF/section-comdat-conflict2.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/section-comdat-conflict2.s`
Purpose: negative test that two sections cannot claim the same COMDAT leader `bar`. Integration is section registry consistency, with the explicit risk being a former crash path.

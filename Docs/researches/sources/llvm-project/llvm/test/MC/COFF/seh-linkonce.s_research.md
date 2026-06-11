# Research: sources/llvm-project/llvm/test/MC/COFF/seh-linkonce.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/seh-linkonce.s`
Purpose: verifies SEH-generated `.xdata` and `.pdata` inherit COMDAT association from a linkonce text section. Important symbol is `weak_func` in `.section .text,"xr",discard,weak_func`; integration is SEH section creation tied to COMDAT text, with risk around emitting standalone unwind sections that lose associative COMDAT semantics.

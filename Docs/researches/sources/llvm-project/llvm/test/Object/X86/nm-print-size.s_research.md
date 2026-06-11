# Research: sources/llvm-project/llvm/test/Object/X86/nm-print-size.s

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/X86/nm-print-size.s`
Purpose: exercises `llvm-nm --print-size` and SysV formatting across odd symbol-size cases. Important symbols are local `a` with explicit size `0xffffffffffffffff`, global `b` with zero size, common `c` of size 4, and absolute `d = 0xffffffffffffffff`; integration is `llvm-mc` to `llvm-nm` in two modes. Study note: the edge cases are negative-looking sizes and how absolute/common symbols report size/address separately.

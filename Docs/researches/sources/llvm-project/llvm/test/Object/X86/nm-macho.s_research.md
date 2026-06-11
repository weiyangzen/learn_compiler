# Research: sources/llvm-project/llvm/test/Object/X86/nm-macho.s

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/X86/nm-macho.s`
Purpose: checks basic `llvm-nm -n` output for Mach-O local text symbols and common symbols. Important visible symbols are local `_f` at address 0 and common `_a` of size 4 declared with `.comm`. Study note: a tiny format-printer smoke test for Mach-O nm ordering and symbol-class letters.

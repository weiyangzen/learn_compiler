# Research: sources/llvm-project/llvm/test/Object/X86/archive-symbol-table.s

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/X86/archive-symbol-table.s`
Purpose: checks archive symbol-table construction for ELF objects containing a weak undefined reference. Important symbols are global `foo` and weak undefined `bar`, with `llvm-ar` building the archive and `llvm-nm --print-armap` expected to include only `foo` in the archive map. Study note: this guards the rule that weak undefineds should not contribute archive index entries.

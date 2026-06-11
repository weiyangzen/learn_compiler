# Research: sources/llvm-project/llvm/test/MC/COFF/dwarf5lineinfo.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/dwarf5lineinfo.s`
Purpose: verifies DWARF v5 `.debug_line` relocations in COFF/Windows GNU objects. Important directives are `.file`, `.loc`, `main: retq`, and `llvm-readobj -r`; integration is DWARF line-table section emission, with risk around correct relocation kinds to `.debug_line_str` and `.text`.

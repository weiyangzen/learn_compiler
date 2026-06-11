# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwp-dwarf64.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwp-dwarf64.s`
Purpose: verifies package-file reading of a DWARF64 `.debug_info.dwo` CU via `.debug_cu_index`. Important pieces are the DWARF64 CU header in `.debug_info.dwo`, a simple abbrev in `.debug_abbrev.dwo`, and a v2-style package index pointing at both contributions. Dependency is DWP unit discovery plus DWARF64 unit-header parsing. Risk: package code often assumes DWARF32 contributions unless explicitly tested.

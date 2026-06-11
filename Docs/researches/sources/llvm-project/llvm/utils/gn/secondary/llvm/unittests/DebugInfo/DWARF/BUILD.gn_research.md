# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/DebugInfo/DWARF/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/DebugInfo/DWARF/BUILD.gn`
Builds `DebugInfoDWARFTests` with DWARF, low-level DWARF, Object/ObjectYAML, CodeGen/AsmPrinter, MC, target registration, and testing support. Role is the main DWARF unit-test binary including synthetic generators/helpers. Risk/study: many tests depend on generated DWARF fixtures built inside the binary, so failures may mix producer and consumer bugs.

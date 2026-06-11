# Research: sources/llvm-project/llvm/test/DebugInfo/X86/symbolize_function_start.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/symbolize_function_start.s`
Purpose: integration test spanning assembly generation, split DWARF, `llvm-symbolizer`, and `llvm-dwarfdump -lookup`, specifically for function-start source attribution. The code emits line info that enters `test.h` after a function starts in `test.cpp`; skeleton and DWO debug info include GNU split-DWARF forms (`DW_AT_GNU_dwo_name`, `DW_AT_GNU_dwo_id`, `DW_FORM_GNU_str_index`, `DW_FORM_GNU_addr_index`) plus `.debug_addr`, pubnames/pubtypes, and line table scaffolding. Dependencies are broad: `llvm-mc`, split-DWARF file emission, symbolizer lookup, line table semantics, and GNU DWO form handling. Risk/study note: this is a high-value end-to-end fixture because a bug in any of skeleton CU, DWO CU, line table, or symbolizer policy can change the reported function start filename.

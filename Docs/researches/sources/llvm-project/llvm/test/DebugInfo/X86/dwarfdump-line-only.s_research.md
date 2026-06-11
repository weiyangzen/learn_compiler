# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-line-only.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-line-only.s`
Purpose: verifies dwarfdump can dump a standalone DWARFv5 line table with no associated CU. The line header uses `.debug_str` for directories and `.debug_line_str` for file names, and the minimal program contains `DW_LNE_set_address` plus `DW_LNE_end_sequence`. Dependencies are line-table parsing without unit context and address-size pickup from the header itself. Study note: useful for tools operating on stripped or partial debug data.

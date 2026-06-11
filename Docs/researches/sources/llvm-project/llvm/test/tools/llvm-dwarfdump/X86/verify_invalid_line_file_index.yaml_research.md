# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_line_file_index.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_line_file_index.yaml`
Purpose: line verifier test for an execution row selecting a nonexistent file index. The `.debug_line` program has one file in the prologue, then executes `DW_LNS_set_file 5`; integration is row-by-row line-state validation, and the main risk is correct reporting of valid index bounds `[1,1]` for DWARF v2 tables.

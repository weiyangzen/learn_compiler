# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_stmt_list.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_stmt_list.yaml`
Purpose: negative test for `DW_AT_stmt_list` pointing beyond `.debug_line`. The YAML creates one CU named `/tmp/main.c` with `DW_AT_stmt_list = 0x1000`; integration is line-table reference validation before line-program parsing, and the main risk is missing bounds checks on section offsets embedded in DIE attributes.

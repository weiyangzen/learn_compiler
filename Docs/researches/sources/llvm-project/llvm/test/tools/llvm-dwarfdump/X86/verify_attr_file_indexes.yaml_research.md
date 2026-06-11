# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_attr_file_indexes.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_attr_file_indexes.yaml`
Purpose: verifier negative test for invalid `DW_AT_decl_file` and `DW_AT_call_file` indexes when a line table exists with only one file entry. Important data is the v4 CU/subprogram/inlined-subroutine DIEs plus a valid `.debug_line` prologue containing one file; integration is `--verify --error-display=details`, and the risk is file-index validation must use the line table’s `[1-1]` range and print the offending DIE contents.

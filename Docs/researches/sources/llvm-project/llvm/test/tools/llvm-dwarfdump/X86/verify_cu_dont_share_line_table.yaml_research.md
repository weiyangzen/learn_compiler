# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_cu_dont_share_line_table.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_cu_dont_share_line_table.yaml`
Purpose: checks verifier rejects two compile units sharing the same `DW_AT_stmt_list` offset. The YAML contains two v4 CUs with identical line-table offsets into a single `.debug_line` program; integration is line-table ownership validation across units, and the key risk is accidental acceptance of shared offsets when walking multiple CUs.

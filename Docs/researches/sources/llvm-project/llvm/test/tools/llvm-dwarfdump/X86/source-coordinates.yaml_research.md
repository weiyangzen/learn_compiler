# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/source-coordinates.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/source-coordinates.yaml`
Purpose: regression test for `llvm-dwarfdump` printing source-coordinate attributes on `DW_TAG_subprogram` and `DW_TAG_inlined_subroutine`. Key DWARF is a tiny v4 ELF with `debug_str`, three abbrevs, and `debug_info` values encoding `DW_AT_decl_line/column` and `DW_AT_call_line/column`; it depends on `yaml2obj | llvm-dwarfdump | FileCheck`, exercises formatting not verification, and is sensitive to `DW_AT_high_pc` form differences (`addr` vs `data4`).

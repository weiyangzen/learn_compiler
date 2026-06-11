# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_curanges_incomplete.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_curanges_incomplete.yaml`
Purpose: negative test for child DIE ranges extending outside an enclosing CU’s `[low_pc, high_pc]`. The DWARF is minimal: one CU named `/tmp/main.c` spanning `0x1000-0x1500` and one subprogram spanning `0x1000-0x2000`; integration is parent/child containment validation, and the study note is that both use explicit address bounds, not `DW_AT_ranges`.

# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_ranges.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_ranges.yaml`
Purpose: negative test for a `DW_AT_ranges` offset outside `.debug_ranges`. The only DIE is a CU named `/tmp/main.c` with `DW_AT_ranges = 0x1000`; integration is section-boundary checking for v4 range-list references, and the risk is failing late or reading arbitrary data past section limits.

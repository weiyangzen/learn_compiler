# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_rnglists.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_rnglists.yaml`
Purpose: v5 counterpart to `verify_invalid_ranges.yaml`, checking `DW_AT_ranges` offset validation against `.debug_rnglists`. The single v5 CU points at offset `0x1000` with no corresponding rnglists data; integration is section-boundary checking for v5 range-list sections, and the regression surface is using the wrong section kind based on DWARF version.

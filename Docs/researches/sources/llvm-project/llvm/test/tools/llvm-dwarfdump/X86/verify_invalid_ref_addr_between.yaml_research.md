# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_ref_addr_between.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_ref_addr_between.yaml`
Purpose: verifies `DW_FORM_ref_addr` is rejected when it lands between DIE boundaries rather than on a real DIE. The reference value `0x11` is inside `.debug_info` but not aligned to any DIE start; integration is offset-to-DIE map validation, and the risk is accepting any in-bounds offset without checking DIE indexing.

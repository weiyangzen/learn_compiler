# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_ref_addr.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_ref_addr.yaml`
Purpose: verifies `DW_FORM_ref_addr` is rejected when the section-relative target is beyond `.debug_info` bounds. The test builds a CU with one subprogram whose `DW_AT_type` uses `0x1234`; integration is global DIE-reference validation, and the key distinction from `verify_invalid_cu_ref.yaml` is section-wide rather than CU-local addressing.

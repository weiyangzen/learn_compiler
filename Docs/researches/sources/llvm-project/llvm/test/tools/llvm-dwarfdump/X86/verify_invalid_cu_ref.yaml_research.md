# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_cu_ref.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_cu_ref.yaml`
Purpose: verifies `DW_FORM_ref4` CU-relative references are rejected when the target offset exceeds the CU size. The test is minimal: CU root with one subprogram whose `DW_AT_type` points to `0x1234`; integration is CU-local ref bounds checking, and the risk is confusing section-relative and CU-relative offsets.

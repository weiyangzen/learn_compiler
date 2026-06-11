# Research: sources/llvm-project/llvm/test/DWARFCFIChecker/X86/spill-two-reg.s

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/spill-two-reg.s`
Positive counterpart showing coordinated `.cfi_adjust_cfa_offset` and `.cfi_same_value` / `.cfi_rel_offset` updates for two spilled registers. The validator still emits warnings due to incomplete change analysis, but no errors are expected.

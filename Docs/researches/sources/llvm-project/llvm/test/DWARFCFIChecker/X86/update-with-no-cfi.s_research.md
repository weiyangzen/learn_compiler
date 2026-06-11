# Research: sources/llvm-project/llvm/test/DWARFCFIChecker/X86/update-with-no-cfi.s

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/update-with-no-cfi.s`
Negative test for mutating registers whose unwind rules are active but unchanged by any CFI directive. It uses `same_value` for four GPRs, writes each, and expects per-register errors; good study case for the validator’s basic dataflow model.

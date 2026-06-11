# Research: sources/llvm-project/llvm/test/DWARFCFIChecker/X86/spill-two-reg-reversed.s

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/spill-two-reg-reversed.s`
Negative test for incorrect unwind-rule restoration order while popping spilled registers. It marks `%rdi`/`%rsi` as same-value, spills both, then restores the wrong rule after pops so the validator should catch the mismatched `%rdi` update.

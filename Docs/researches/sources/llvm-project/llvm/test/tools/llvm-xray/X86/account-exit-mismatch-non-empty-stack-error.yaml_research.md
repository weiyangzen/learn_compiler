# Research: sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-exit-mismatch-non-empty-stack-error.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-exit-mismatch-non-empty-stack-error.yaml`
Purpose: error-path test where an exit record mismatches the current non-empty stack under deduction mode. Important behavior is stack printing with `#1 @(1)` and the distinction between fatal default mode and `-k`. Dependencies are the same accounting engine plus sibling-call deduction. Integration role is ensuring mismatches are reported with stack context; risk is stable wording/format assumptions.

# Research: sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-recursive-calls-only-tail-call-deduction.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-recursive-calls-only-tail-call-deduction.yaml`
Purpose: tests interaction between sibling-call deduction and `--recursive-calls-only`. Important behavior is that func-id `2` gets a deduced call but is not recursive, so the recursive-only output is empty even though `-d` finds more calls in the full view. Dependencies are deduction mode, post-filtering, and the simple instrmap. Integration role is semantics coverage for filtering after repaired traces; risk is confusion between “multiple calls” and “recursive calls.”

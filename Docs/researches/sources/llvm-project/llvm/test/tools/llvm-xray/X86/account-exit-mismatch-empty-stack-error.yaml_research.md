# Research: sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-exit-mismatch-empty-stack-error.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-exit-mismatch-empty-stack-error.yaml`
Purpose: error-path test for an exit record seen on an empty thread stack. Important configuration is a single exit record and dual RUN modes: default failure and `-k` keep-going. Dependencies are diagnostic formatting and account-tool error handling. Integration role is graceful handling of fork-like or truncated traces; risk is only output-text churn.

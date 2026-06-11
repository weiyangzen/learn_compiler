# Research: sources/llvm-project/llvm/test/MC/AArch64/LFI/return.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LFI/return.s`
Positive LFI rewrite coverage for return-address sanitization: whenever `x30` is set by data movement or loads before `ret`, the assembler injects `add x30, x27, w30, uxtw` immediately before returning. This captures the interaction between return-address materialization and LFI sandbox base masking. Integration role is post-parse instruction rewriting on `aarch64_lfi`; risk is missing some producer patterns of `x30`.

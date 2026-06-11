# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-pauthlr-diagnostics.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-pauthlr-diagnostics.s`
Negative parser coverage for `autiasppc`, `retabsppc`, and `retaasppc` PC-relative forms, rejecting bad immediates, negative/non-encodable offsets, and register operands where labels/offsets are required. It focuses on the specialized operand model introduced by PAUTH-LR.

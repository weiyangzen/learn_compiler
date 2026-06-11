# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/addspl-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addspl-diagnostics.s`
Small negative parser test for `addspl`, asserting the immediate range `[-32,31]` and rejecting register operands in the third slot. This is effectively a syntax/constant-range spec for the instruction. Integration role is immediate validation in the SME parser.

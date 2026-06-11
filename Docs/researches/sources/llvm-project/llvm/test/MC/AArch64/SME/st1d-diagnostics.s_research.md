# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/st1d-diagnostics.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1d-diagnostics.s`
Negative MC test for SME `st1d` parsing/validation. It exercises matrix operand shape (`za[0-7]{h|v}.d`), selector register range `w12-w15`, lane offset range `[0,1]`, predicate restriction `p0-p7` without `/z` or `/m`, and memory operand form with required `lsl #3`; all checks are driven by `llvm-mc -mattr=+sme` plus `FileCheck` line-anchored diagnostics. Integration role is assembler diagnostic coverage for 64-bit tile stores; risk is mostly brittleness because exact error text and operand-order parsing are asserted.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sdot-diagnostics.s

Source group: `group-006719-6f8b15de8ebf`
Grouped report: `Docs/researches/groups/group-006719-6f8b15de8ebf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sdot-diagnostics.s`
- Purpose: partial negative test for SME2 `sdot`, aimed at operand-range validation for ZA select registers, slice offsets, lane indices, and restricted source vector registers.
- Important symbols/configuration: `not llvm-mc ... -mattr=+sme2` plus `FileCheck`; diagnostics assert specific range messages for `w8..w11`, select-offset immediates `[0,7]`, lane `[0,3]`, and restricted third operand register `z0.h..z15.h`.
- Dependencies: SME2 `sdot` parsing for ZA accumulation form `za.s[wN, imm, vgx2/vgx4], {z...}, zM.h[lane]`, including special restricted-register classes and lane-size-aware bounds.
- Integration role: this file documents the operand contract for the matrix dot-product form even without showing any valid encodings; it is especially useful for understanding assembler-side semantic checks on compound operands.
- Risks/study notes: because only diagnostics are visible here, positive coverage must live elsewhere; from this partial view, the key rules are that select-register range depends on form, lane bounds depend on `.h`, and the element source register is constrained to the low half of the Z register file.

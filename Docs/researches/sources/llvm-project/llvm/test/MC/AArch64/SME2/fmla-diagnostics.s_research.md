# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fmla-diagnostics.s

Source group: `group-006717-d96061788404`
Grouped report: `Docs/researches/groups/group-006717-d96061788404_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fmla-diagnostics.s`
Purpose: negative diagnostics for SME2 `fmla`, including forms that also require `+sme-f64f64`.

Important symbols/configuration: `RUN` enables `+sme2,+sme-f64f64`. Cases cover index offset range `[0,7]`, ZA select register range `w8`-`w11`, matrix suffix expectations (`za.d` vs invalid `za.b`), invalid vector grouping (`vgx2` vs `vgx4` mismatches), invalid vector list structure/alignment, and element-type mismatches.

Dependencies: `llvm-mc`, `FileCheck`, SME2, `sme-f64f64`.

Integration role: defends a large operand surface for fused multiply-add into ZA tiles across scalar, indexed, and list-based forms.

Risks/study notes: this file shows multiple matcher layers: matrix element size gates instruction families before list validation. The extra `+sme-f64f64` dependency indicates at least some `.d` paths are feature-sensitive beyond baseline SME2.

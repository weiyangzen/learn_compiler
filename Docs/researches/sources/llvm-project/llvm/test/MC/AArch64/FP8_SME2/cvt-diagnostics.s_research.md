# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/cvt-diagnostics.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/cvt-diagnostics.s`
Purpose: negative diagnostics for SME2 FP8 conversion instructions operating on SVE vector lists. Important mnemonics are `f1cvt`, `f1cvtl`, `bf1cvt`, `bf1cvtl`, `bf2cvt`, `bf2cvtl`, `f2cvt`, `f2cvtl`, `fcvt`, `fcvtn`, and `bfcvt`; failures cover malformed vector-list syntax, element-width mismatches, invalid list alignment/multiplicity, and wrong operand kinds. Dependencies/integration: `llvm-mc -mattr=+sme2,+fp8`. Risks/study notes: this file is the best visible spec for SME2 vector-list constraints like “first vector is a multiple of 2/4.”

# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvvfmm.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvvfmm.s`
Purpose: Positive coverage for floating-point matrix multiply-accumulate instructions.
Important symbols/configuration: Requires `+experimental-zvvfmm`; covers `vfmmacc`, widening/scaled `vfwmmacc/vfqmmacc/vf8wmmacc` with and without `v0.scale`, plus implicit-scale forms `vfwimmacc/vfqimmacc/vf8wimmacc`.
Dependencies/integration: Tests encoding and feature gating for both plain and scale-controlled matrix FP ops.
Risks/study notes: Compare with invalid tests to separate legal unmasked base forms from legal `.scale` forms. The opcode family is compactly represented by changes in the top encoding byte.

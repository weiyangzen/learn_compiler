# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8/fmmla.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/fmmla.s`
Purpose: positive encoding/disassembly test for FP8 `fmmla`. Important forms are `fmmla v0.8h, v1.16b, v2.16b` and `fmmla v0.4s, v1.16b, v2.16b`, each tied to a different feature (`f8f16mm` vs `f8f32mm`). Dependencies/integration: `llvm-mc`, `llvm-objdump`, feature toggling. Risks/study notes: very compact but clearly separates the two matrix-accumulator widths.

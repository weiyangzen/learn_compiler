# Research: sources/llvm-project/llvm/test/MC/ARM/mve-integer.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mve-integer.s`
Purpose: positive and negative coverage for MVE integer/vector-immediate, arithmetic, saturating, halving, absolute/negate, reduction, and duplication instructions. Important symbols include `vmov.i*`/`vmov.f32`, `vmul`, `vqrdmulh`, `vqdmulh`, `vsub/vadd`, `vqsub/vqadd`, `vabd`, `vrhadd/vhadd/vhsub`, `vdup`, `vcls/vclz`, `vneg/vabs/vqneg/vqabs`, and VPT-predicated forms. Integration role is core MVE integer encoding suite; study note: even the file named “integer” intentionally includes immediate FP32 materialization because MVE reuses that encoding space.

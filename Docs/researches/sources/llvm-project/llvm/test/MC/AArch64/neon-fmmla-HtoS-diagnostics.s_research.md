# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-fmmla-HtoS-diagnostics.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-fmmla-HtoS-diagnostics.s`
Purpose: negative coverage for half-to-single `fmmla` (`+f16f32mm`) operand/vector-kind validation. Important cases distinguish generic “invalid operand for instruction” from “invalid vector kind qualifier,” which means the parser and semantic checker are expected to fail at different stages depending on the suffix. Integration role is safeguarding the matrix multiply-accumulate instruction’s shape contract (`v?.4s, v?.8h, v?.8h` only); risk is that only vector-width/type errors are checked, not feature gating or alias behavior. Study note: the `.4s` destination is valid for H-to-S FMMLA only when sources are `.8h`.

# Research: sources/llvm-project/llvm/test/MC/ARM/neon-convert-encoding.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-convert-encoding.s`
Purpose: covers NEON conversion instructions `vcvt` between `f32`, `s32`, and `u32`, including fixed-point immediate variants and FP16/FP32 vector conversions. Dependencies/integration: this is mainly encoding-plus-alias coverage showing that `#0` fixed-point converts print as the plain convert form, so the useful study note is the distinction between true fixed-point encodings and canonical no-immediate spellings.

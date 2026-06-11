# Research: sources/llvm-project/llvm/test/MC/Mips/micromips/valid-fp64.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips/valid-fp64.s`
- Purpose: positive fp64 microMIPS coverage for selected double-precision and conversion instructions.
- Important symbols/config: runs on `mips32r3` with `+micromips,+fp64`; checks both encodings and chosen `MCInst` names such as `FADD_D64_MM`, `CVT_D64_S_MM`, `MFHC1_D64_MM`.
- Integration/risk/study notes: narrower than the larger FPU file, but specifically confirms the fp64 variants select `D64` forms rather than `D32`.

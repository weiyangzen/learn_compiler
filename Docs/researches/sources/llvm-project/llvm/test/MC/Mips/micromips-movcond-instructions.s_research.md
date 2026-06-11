# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-movcond-instructions.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-movcond-instructions.s`
- Purpose: checks conditional integer move encodings for register-zero and FP-condition variants.
- Important symbols/config: covers `movz`, `movn`, `movt`, `movf` with `-show-inst`; validates `MOVZ_I_MM`, `MOVN_I_MM`, `MOVT_I_MM`, `MOVF_I_MM`.
- Integration/risk/study notes: useful for separating integer conditional moves from the FPU conditional move family in the larger FPU test.

# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-fpu64-instructions.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-fpu64-instructions.s`
- Purpose: verifies FP64-only microMIPS indexed load/store encodings.
- Important symbols/config: uses `-mattr=micromips,fp64` and checks `luxc1`/`suxc1` in little and big endian, including `MCInst` names `LUXC1_MM` and `SUXC1_MM`.
- Integration/risk/study notes: very focused feature-gating test; good starting point for confirming fp64 enables extra load/store forms without pulling in the broader FPU suite.

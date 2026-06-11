# Research: sources/llvm-project/llvm/test/MC/Mips/micromips32r6-eva.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips32r6-eva.s`
- Purpose: verifies EVA-specific microMIPS32r6 instruction encodings.
- Important symbols/config: `-mcpu=mips32r6 -mattr=+micromips,+eva`; checks `prefe`, `cachee`, `lle/sce`, EVA byte/half/word loads and stores, with `MCInst` names like `PREFE_MM`, `LWE_MM`, `SWE_MM`.
- Integration/risk/study notes: isolates EVA behavior from the much larger r6 valid suite, making feature-gating regressions easier to localize.

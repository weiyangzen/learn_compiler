# Research: sources/llvm-project/llvm/test/MC/Mips/eva/invalid_R6.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/eva/invalid_R6.s`
R6-specific negative EVA test. It combines feature rejection for EVA instructions removed in R6 (`lwle/lwre/swle/swre`) with still-valid operand validation for remaining EVA forms like `lle/lwe/sbe/sce/she/swe`. Study note: this file separates ISA-revision availability from general EVA availability.

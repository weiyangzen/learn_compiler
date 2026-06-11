# Research: sources/llvm-project/llvm/test/MC/Mips/eva/invalid.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/eva/invalid.s`
Negative EVA operand-validation test with `+eva` enabled on pre-R6. It checks immediate range on `cachee/prefe`, invalid register numbers for load/store EVA forms, and 9-bit signed offset bounds on `lle/lwe/sbe/sce/she/swe`. Integration role is operand checker coverage once the feature gate is satisfied.

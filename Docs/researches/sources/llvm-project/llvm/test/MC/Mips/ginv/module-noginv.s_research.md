# Research: sources/llvm-project/llvm/test/MC/Mips/ginv/module-noginv.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/ginv/module-noginv.s`
Companion directive test for `.module noginv` when command-line `+ginv` is enabled. It verifies assembly prints `.module noginv` and the ABI flags omit the GINV ASE bit. Study note: this proves source directives can suppress feature metadata even if the assembler supports the instructions.

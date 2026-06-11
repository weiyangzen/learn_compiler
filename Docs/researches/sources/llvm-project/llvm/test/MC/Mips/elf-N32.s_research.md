# Research: sources/llvm-project/llvm/test/MC/Mips/elf-N32.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/elf-N32.s`
Focused relocation test for N32 ABI GP-relative negated expressions. The important path is `%hi(%neg(%gp_rel(foo+4)))` and `%lo(...)`, which should become paired `R_MIPS_GPREL16` with `R_MIPS_SUB` and `R_MIPS_HI16/LO16` in `.rela.text`. Integration role is verifying ABI-specific relocation composition for function prologue GP setup; risk is that it only covers one expression shape.

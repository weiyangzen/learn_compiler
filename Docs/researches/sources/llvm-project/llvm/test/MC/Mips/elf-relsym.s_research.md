# Research: sources/llvm-project/llvm/test/MC/Mips/elf-relsym.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/elf-relsym.s`
Symbol-table test ensuring assembler-created local data labels survive as named symbols. Important symbols are `$CPI0_0`, `$CPI0_1`, `$.str`, and `$.str1`, referenced through `%got`/`%lo` access patterns in `foo1`. Integration role is checking that relocatable-symbol emission preserves constant-pool and string symbols for later relocation/link use; risk is no direct relocation assertion here.

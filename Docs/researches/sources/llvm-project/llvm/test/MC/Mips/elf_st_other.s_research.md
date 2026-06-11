# Research: sources/llvm-project/llvm/test/MC/Mips/elf_st_other.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/elf_st_other.s`
Symbol-table `st_other` test for microMIPS-marked functions. `f1` is assembled under `.set micromips` and should get `Other (0x80)`, while object `d1` and normal function `f2` remain `0`. Integration role is ensuring per-symbol ISA-mode tagging is applied only to executable microMIPS symbols.

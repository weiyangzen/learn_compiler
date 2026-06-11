# Research: sources/llvm-project/llvm/test/MC/Mips/elf-gprel-32-64.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/elf-gprel-32-64.s`
Relocation test for `.gpdword` entries in `.rodata` under N64-style output. The jump table `$JTI0_0` with four `.gpdword ($BB0_n)` entries should yield four `R_MIPS_GPREL32/R_MIPS_64/R_MIPS_NONE` relocations in `.rela.rodata`. Integration role is validating GP-relative 32-bit data relocations in 64-bit ELF; study note: code body is only scaffolding to place the table.

# Research: sources/llvm-project/llvm/test/MC/Mips/elf_eflags_abicalls.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/elf_eflags_abicalls.s`
Single-case test that `.abicalls` sets the PIC/CPIC-related e_flags bits for `mips32` O32 output. It checks one raw flag value, `0x50001006`, matching GCC/GAS expectations. Integration role is narrow regression protection for directive-driven flag mutation.

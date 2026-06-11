# Research: sources/llvm-project/llvm/test/MC/Mips/elf_eflags_pic2.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/elf_eflags_pic2.s`
Checks that `.option pic2` alone sets the PIC-related flag word `0x50001006`. It is the positive counterpart to `pic0.s`. Narrow integration role: assembler option handling into ELF flags.

# Research: sources/llvm-project/llvm/test/MC/Mips/elf_eflags_noreorder.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/elf_eflags_noreorder.s`
Tiny directive-driven flag test for `.set noreorder`, expecting `0x50001005`. It isolates the reordering bit without PIC/microMIPS noise. Integration role is verifying assembler scheduling-mode state reaches ELF metadata.

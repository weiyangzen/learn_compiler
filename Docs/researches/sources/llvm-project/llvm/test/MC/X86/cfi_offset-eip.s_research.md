# Research: sources/llvm-project/llvm/test/MC/X86/cfi_offset-eip.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/cfi_offset-eip.s`
Purpose: regression that `%eip` is accepted in `.cfi_offset` in 32-bit mode. Important symbols/config: `.cfi_startproc`, `.cfi_def_cfa %edx, 0`, `.cfi_offset %eip, 24`, and `.cfi_register %esp, %ecx`. Integration role: touches DWARF CFI parsing in the assembler rather than instruction encoding; risk/study note: there is no post-assembly frame-info check here, so the test mainly guards parser acceptance and non-crash behavior.

# Research: sources/llvm-project/llvm/test/MC/X86/elf-reloc-size.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/elf-reloc-size.s`
Purpose: verify `@SIZE` expressions produce `R_X86_64_SIZE32`/`R_X86_64_SIZE64` relocations with correct signed addends. Important symbols/config: `foo@SIZE`, `foo@SIZE+32`, `foo@SIZE-32` in both text and data. Integration role: tests ELF relocation lowering for symbol-size references; risk/study note: good study file for how addends are preserved across relocation widths.

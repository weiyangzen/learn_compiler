# Research: sources/llvm-project/llvm/test/MC/X86/elf-reloc-got.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/elf-reloc-got.s`
Purpose: ELF relocation test for `@GOT` on `movabs` into `%rax`. Important symbols/config: custom executable section `.GOT64`, symbols `dat`, `und`, `.GOT64`, and expected `R_X86_64_GOT64` relocations. Integration role: validates relocation kind selection for absolute-GOT references, including section-symbol references; risk/study note: narrow but ABI-relevant.

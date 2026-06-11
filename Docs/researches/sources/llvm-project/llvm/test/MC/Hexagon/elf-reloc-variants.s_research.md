# Research: sources/llvm-project/llvm/test/MC/Hexagon/elf-reloc-variants.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/elf-reloc-variants.s`
Purpose: exercises Hexagon ELF relocation selection for GOT, IE-GOT, TPREL, and PCREL forms. Integration role is `HexagonELFObjectWriter::getRelocType()` coverage, with risk around choosing the wrong paired relocation family.

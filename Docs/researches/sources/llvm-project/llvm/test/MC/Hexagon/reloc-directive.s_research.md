# Research: sources/llvm-project/llvm/test/MC/Hexagon/reloc-directive.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/reloc-directive.s`
Tests textual `.reloc` parsing/printing and emitted relocation records. Important coverage includes symbolic and absolute addends, `R_HEX_{NONE,8,16,32}`, and BFD relocation aliases; it depends on both assembler pretty-printing and object relocation tables. Risk is dual-surface brittleness because the file checks both asm echoing and ELF output.

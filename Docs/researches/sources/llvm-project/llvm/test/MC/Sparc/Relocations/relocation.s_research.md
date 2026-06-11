# Research: sources/llvm-project/llvm/test/MC/Sparc/Relocations/relocation.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/Relocations/relocation.s`
Purpose: baseline relocations without explicit specifiers. It exercises calls to local/other-section/undefined symbols, branch relocations of several widths, data relocations in `.word/.xword/.byte/.half`, and a final `a-.` expression case; integration role is default relocation inference coverage complementary to the specifier test.

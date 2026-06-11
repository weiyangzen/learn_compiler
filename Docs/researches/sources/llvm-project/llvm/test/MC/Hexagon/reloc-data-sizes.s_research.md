# Research: sources/llvm-project/llvm/test/MC/Hexagon/reloc-data-sizes.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/reloc-data-sizes.s`
ELF relocation-size coverage for `.word`, `.short`, `.byte`, GOT, TPREL, and 8-byte data directives on Hexagon. Important note is that 8-byte data fixups collapse to `R_HEX_32` on this 32-bit target, validated via `.8byte` and `.quad`; it integrates with `HexagonELFObjectWriter` fixup lowering. Risk is subtle target-width assumptions; study the comment explaining why FK_Data_8 is not a distinct 64-bit relocation here.

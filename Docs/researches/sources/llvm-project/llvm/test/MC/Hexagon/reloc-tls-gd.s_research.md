# Research: sources/llvm-project/llvm/test/MC/Hexagon/reloc-tls-gd.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/reloc-tls-gd.s`
Covers TLS-related extended relocations in memory operands. Important symbols are `@GDGOT`, `@IEGOT`, `@TPREL`, and `@DTPREL`, each expected to map to a specific `R_HEX_*` relocation; it integrates as TLS relocation selection coverage. Risk is low but target ABI critical.

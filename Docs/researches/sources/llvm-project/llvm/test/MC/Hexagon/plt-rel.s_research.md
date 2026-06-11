# Research: sources/llvm-project/llvm/test/MC/Hexagon/plt-rel.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/plt-rel.s`
Covers PLT-related relocations for `@GDPLT` and `@LDPLT`, both direct and extended `##` call forms. Important outputs are `R_HEX_*_PLT_B22_PCREL` and paired extended variants `*_B32_PCREL_X` plus `*_B22_PCREL_X`; it integrates as ELF relocation mapping coverage. Risk is suffix-heavy relocation nomenclature; study by direct-vs-extended and GD-vs-LD pairs.

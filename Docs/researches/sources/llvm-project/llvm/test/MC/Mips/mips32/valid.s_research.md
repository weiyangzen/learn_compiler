# Research: sources/llvm-project/llvm/test/MC/Mips/mips32/valid.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32/valid.s`
Main positive MIPS32 corpus: it checks base ISA plus MIPS32 additions such as `fcc1..7` branch/compare encodings, `cache`, `clo/clz`, `deret/eret`, `madd/msub`, `movf/movn/movt/movz`, `pref`, `sdbbp`, selector-bearing `mfc0/mtc0`, and `%hi/%lo(g_8)` relocation forms. Key visible symbols/config are `a:`, `1:`, `g_8`, `.set noat`, `-show-encoding -show-inst`, and many explicit `MCInst` IDs; integration-wise this is the canonical “accepted syntax, aliases, encodings, fixups, and printer output” reference, but many checks rely on exact canonicalization rather than source spelling.

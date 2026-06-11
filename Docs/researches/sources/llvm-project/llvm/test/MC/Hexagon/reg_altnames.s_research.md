# Research: sources/llvm-project/llvm/test/MC/Hexagon/reg_altnames.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/reg_altnames.s`
Checks alternative scalar register names like `lr`, `sp`, and `fp.l`. Important forms are `xor(r21, lr)`, `sub(lr, r21)` storing to `sp`, and immediate assignment to `fp.l`; it depends on alias tables in the assembler and pretty-printer. Risk is alias ambiguity with architectural names; study as alias normalization coverage.

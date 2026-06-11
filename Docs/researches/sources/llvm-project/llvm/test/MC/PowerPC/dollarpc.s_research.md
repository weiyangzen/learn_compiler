# Research: sources/llvm-project/llvm/test/MC/PowerPC/dollarpc.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/dollarpc.s`
Encoding test for branch expressions using `$` as the current location (`bdnz $-8`). It checks endian-sensitive encoding only; study note is that PPC branch-expression parsing recognizes `$` as PC-like shorthand.

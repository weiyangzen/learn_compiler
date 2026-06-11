# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fmlsl.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fmlsl.s`
This is the positive encoding suite for widening `fmlsl` into `za.s`, gated only by `+sme2`. It exercises plain register forms, indexed halfword lanes, `vgx2` and `vgx4` list operands, vector-vs-vector-list variants, and shorthand/canonical spellings like `za.s[w8,0:1]` and `{z0.h-z1.h}`. It is the functional companion to the diagnostics file, and its main study value is showing how slice notation (`0:1`, `2:3`, etc.) maps onto encodings and normalized disassembly.

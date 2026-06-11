# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqneg.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqneg.s`
Positive encoding/disassembly test for predicated `sqneg` across all vector widths, plus legal `movprfx` adjacency. It pins bytes and pretty-printing for the predicated unary saturating negate family; study note is the near-parallel structure with `sqabs.s`.

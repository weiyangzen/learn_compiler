# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/smax.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/smax.s`
Positive `smax` coverage; it includes immediate forms for all widths, predicated vector-vector forms for all widths, and legal `movprfx` examples for both predicated and immediate variants. It integrates as a broad encoding matrix with alias-free pretty-printing because immediates are forced decimal.

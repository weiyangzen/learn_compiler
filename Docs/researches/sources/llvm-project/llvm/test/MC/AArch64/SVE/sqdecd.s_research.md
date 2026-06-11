# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecd.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecd.s`
Positive `sqdecd` matrix; it covers scalar 64-bit form, mixed `x/w` form, vector `.d` form, aliases, named patterns, raw numeric patterns, and legal unpredicated `movprfx` sequences before vector forms. Study note: this family uses distinct opcode regions for scalar vs vector destinations while sharing the same pattern vocabulary.

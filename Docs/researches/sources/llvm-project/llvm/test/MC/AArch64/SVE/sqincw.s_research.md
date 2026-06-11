# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincw.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincw.s`
Positive `sqincw` matrix; it covers scalar `x`, mixed `x/w`, vector `.s`, aliases, `pow2`, named `vl*`, numeric patterns, and legal unpredicated `movprfx` before vector forms. Study note: the family files collectively document how pattern encodings are reused across all lane widths.

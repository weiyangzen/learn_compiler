# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-neg.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-neg.s`
Purpose: scalar `neg` and saturating `sqneg` coverage. Important symbols are byte/half/word/double scalar forms for the saturating variant, with only `d` for plain `neg` in this file; config is `+neon`. Integration role is unary scalar arithmetic coverage mirroring vector misc tests; risk is narrow positive-path only. Study note: compare with `neon-scalar-abs.s` for the paired absolute/negate families.

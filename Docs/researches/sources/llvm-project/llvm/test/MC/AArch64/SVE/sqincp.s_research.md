# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincp.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincp.s`
Positive `sqincp` coverage; like `sqdecp.s`, it shows scalar forms keyed by predicate element width and vector forms where predicate width is inferred/canonicalized from destination width. It is useful for studying predicate-width-dependent scalar counters.

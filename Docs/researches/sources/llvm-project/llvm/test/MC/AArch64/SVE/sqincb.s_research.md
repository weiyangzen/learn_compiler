# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincb.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincb.s`
Positive `sqincb` coverage; it mirrors `sqdecb.s` with increment semantics, alias folding of `all` and `mul #1`, and the same visible pattern vocabulary. Integration role is to lock the increment opcode family separately from decrement.

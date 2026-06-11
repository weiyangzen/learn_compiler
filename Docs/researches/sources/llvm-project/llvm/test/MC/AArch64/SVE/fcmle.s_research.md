# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmle.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmle.s`
Positive `fcmle` coverage; immediate `#0.0` forms stay `fcmle`, while register/register forms disassemble canonically as `fcmge` with reversed operands. This makes alias behavior the key study point.

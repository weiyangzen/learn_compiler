# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-predres.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-predres.s`
Positive counterpart for FEAT_PREDRES. It validates `cfp rctx, x0`, `dvp rctx, x1`, and `cpp rctx, x2`, and confirms explicit feature requirements via `predres`. Integration role is narrow but important because these mnemonics do not resemble normal ALU syntax.

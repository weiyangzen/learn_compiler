# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-compare-instructions.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-compare-instructions.s`
Purpose: very broad compare/mask encoding suite for integer and FP NEON instructions plus aliases. Important symbols include relational aliases (`cmls/cmle/cmlo/cmlt`, `fcmle/fcmlt`), zero-immediate forms, and FP16/FP32/FP64 variants; integration is alias canonicalization + encoding selection, with risk around operand reversal semantics.

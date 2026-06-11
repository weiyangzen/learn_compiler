# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-shift-imm.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-shift-imm.s`
Purpose: extensive scalar immediate-shift coverage: plain shifts, rounding shifts, accumulate variants, saturating left shifts, insert/extract (`sri/sli`), and narrowing right-shift families (`sqshrn/uqshrn/sqrshrn/uqrshrn/sqshrun/sqrshrun`). Important symbols are immediate ranges encoded per source width and the presence of both unary narrowing and binary insert-like forms; config is `+neon`. Integration role is a dense parser/encoder regression set for scalar immediate shift syntax; risk is that only a few immediates are sampled, not full boundary ranges. Study note: this file is the scalar counterpart to the much larger vector immediate-shift matrix.

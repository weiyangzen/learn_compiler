# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/addi.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/addi.s`
Purpose: verifies immediate-add unsigned LASX forms `xvaddi.{bu,hu,wu,du}`. Important detail: each sampled immediate is in-range and exercises the parser’s immediate field encoding. Role: protects immediate operand packing for vector add-immediate instructions. Study note: range enforcement is intentionally separated into `invalid-imm.s`.

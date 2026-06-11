# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/fcompare.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/fcompare.s`
Purpose: tests floating compare instructions for equality, inequality, less-than, less-or-equal, and their greater-than/greater-or-equal aliases. Important symbols include alias rewrites `vmfgt.vv` -> `vmflt.vv` and `vmfge.vv` -> `vmfle.vv` via operand swap, while scalar-FP greater-than/greater-or-equal forms remain direct mnemonics. Integration role: validates both encoding tables and assembler canonicalization for floating mask-producing comparisons. Risk/study note: masked destination `v0` is explicitly covered for `vmfeq`, which matters because mask register constraints are stricter than ordinary vector destinations.

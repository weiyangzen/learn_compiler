# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/macc.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/macc.s`
Purpose: tests integer multiply-accumulate families, including signed/unsigned widening forms and sign-negated variants: `vmacc`, `vnmsac`, `vmadd`, `vnmsub`, `vwmacc{,u,su,us}`. Important symbols are `.vv` and `.vx` forms plus masked/unmasked variants. Integration role: locks down a dense arithmetic opcode region similar to FP FMACC coverage but for integer/vector ALU. Study note: the widening accumulator families are especially important because they interact with overlap restrictions tested separately in `invalid.s`.

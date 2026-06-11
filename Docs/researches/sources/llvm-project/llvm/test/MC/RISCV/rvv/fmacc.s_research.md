# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/fmacc.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/fmacc.s`
Purpose: exhaustive fused floating multiply-add/subtract and widening fused multiply-accumulate coverage, including sign-negated variants (`vfnmacc`, `vfnmadd`, `vfnmsac`, `vfnmsub`) and widening families (`vfwmacc`, `vfwnmacc`, `vfwmsac`, `vfwnmsac`). Important symbols are the dense `.vv` and `.vf` matrix plus masked/unmasked variants. Integration role: locks down a very large, table-driven FP opcode block that is easy to regress in decoder/printer generation. Risk/study note: because the mnemonic space is visually repetitive, this file mainly protects against swapped funct bits or sign-variant mixups.

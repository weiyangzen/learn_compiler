# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvbb.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvbb.s`
Purpose: Positive tests for vector basic bit-manipulation instructions.
Important symbols/configuration: Requires `+zve32x,+zvbb`; covers unary ops `vbrev.v`, `vclz.v`, `vcpop.v`, `vctz.v` and widening shifts `vwsll.vv/vx/vi`, all masked.
Dependencies/integration: Exercises `Zvbb` feature checks, encoding tables, and canonical disassembly on `riscv32`.
Risks/study notes: Only masked forms are sampled here, so it is primarily a mask-bit and opcode-family regression suite. `vwsll.vi` immediate `29` is a good example of encoded shift-immediate handling.

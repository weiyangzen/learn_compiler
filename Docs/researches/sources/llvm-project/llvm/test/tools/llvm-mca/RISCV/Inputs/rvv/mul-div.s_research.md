# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/mul-div.s

Source group: `group-007074-3ad115aa8796`
Grouped report: `Docs/researches/groups/group-007074-3ad115aa8796_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/mul-div.s`
- Purpose: integer multiply/divide/remainder input suite, including high-half, widening, and saturating multiply variants.
- Important symbols/config: covers `vmul`, `vdiv`, `vdivu`, `vrem`, `vremu`, `vmulh`, `vmulhu`, `vmulhsu`, widening multiplies `vwmul*`, and saturating `vsmul`; `vv` and `vx` forms are both present.
- Dependencies/integration: uses scalar `x30` and widening register groups `v8`/`v16`/`v24`; this file feeds integer ALU and long-latency divide/multiply paths into the `llvm-mca` RVV input set.
- Risks/study notes: widening and signedness combinations are the main correctness hazard in maintenance; only one scalar register and no masked forms are used, so the file isolates opcode-family coverage rather than operand-pressure realism.

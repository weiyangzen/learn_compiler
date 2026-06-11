# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/fma.s

Source group: `group-007074-3ad115aa8796`
Grouped report: `Docs/researches/groups/group-007074-3ad115aa8796_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/fma.s`
- Purpose: input suite for integer, widening-integer, and widening-FP fused multiply/add-subtract families.
- Important symbols/config: `vmacc`/`vmadd`/`vnmsac`/`vnmsub` cover scalar and vector forms; widening integer MAC variants include `vwmacc*`; widening FP MAC variants include `vfwmacc`, `vfwmsac`, `vfwnmacc`, `vfwnmsac` with both `.vf` and `.vv`.
- Dependencies/integration: uses integer scalar regs `x8`/`x16`, FP reg `f16`, and vector groups `v8`, `v16`, `v24`; it is a dense opcode matrix intended to feed RVV scheduling/resource modeling.
- Risks/study notes: widening ops rely on distinct source/destination register groups, so copy/paste mistakes would be easy and hard to spot; no masking or policy variation beyond `tu, mu`; this is a good reference for the opcode naming pattern between accumulate/add/subtract and signedness.

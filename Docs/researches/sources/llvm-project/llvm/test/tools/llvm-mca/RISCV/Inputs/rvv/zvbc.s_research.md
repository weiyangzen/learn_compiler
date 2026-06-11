# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/zvbc.s

Source group: `group-007075-d52d72dc088d`
Grouped report: `Docs/researches/groups/group-007075-d52d72dc088d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/zvbc.s`
- Purpose: minimal RVV `Zvbc` input file for vector carry-less multiply instructions.
- Important symbols/configuration: comment states these instructions “only work with EEW=64”; all blocks use `vsetvli ... e64` with LMUL `m1/m2/m4/m8`. Covered ops are `vclmul.{vv,vx}` and `vclmulh.{vv,vx}`.
- Dependencies: requires vector crypto bit-manip extension support plus RVV; intended for inclusion by another test rather than direct execution.
- Integration role: provides a compact operand matrix for verifying llvm-mca/assembler acceptance of `Zvbc` instructions at supported vector widths.
- Risks: only `.vv` and `.vx` forms are exercised; no masking or alternative tail/mask policies beyond `tu, mu`.
- Study notes: the `m8` block switches to `v8/v12/v24`, which avoids illegal overlapping wide-register groupings and is worth noting when reading RVV test style.

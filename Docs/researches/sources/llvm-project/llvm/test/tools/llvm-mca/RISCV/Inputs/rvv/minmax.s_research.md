# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/minmax.s

Source group: `group-007074-3ad115aa8796`
Grouped report: `Docs/researches/groups/group-007074-3ad115aa8796_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/minmax.s`
- Purpose: compact corpus for signed and unsigned vector min/max instructions.
- Important symbols/config: uses the standard `vsetvli ... tu, mu` pattern; covers `vmax`, `vmaxu`, `vmin`, `vminu` in `vv` and `vx` forms across the visible `SEW`/`LMUL` matrix.
- Dependencies/integration: relies only on integer/vector RVV syntax with scalar source `x30`; acts as a focused arithmetic input file rather than mixed-category coverage.
- Risks/study notes: there are no immediate forms here, so scalar-vs-immediate scheduling differences are out of scope; because all operand registers are reused (`v8`, `x30`), semantic diversity is low but opcode/encoding diversity is high.

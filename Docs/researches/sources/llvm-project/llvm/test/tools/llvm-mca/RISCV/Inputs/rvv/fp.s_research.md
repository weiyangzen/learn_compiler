# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/fp.s

Source group: `group-007074-3ad115aa8796`
Grouped report: `Docs/researches/groups/group-007074-3ad115aa8796_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/fp.s`
- Purpose: broad floating-point RVV opcode corpus spanning comparisons, arithmetic, classify/sign ops, fused ops, reciprocal/sqrt approximations, moves, and widening arithmetic.
- Important symbols/config: repeated `vsetvli x28, x0, e16|e32|e64, ...`; mixes scalar-FP (`ft0`, `f8`) and vector-vector forms; notable families include `vmf*` compares, `vfadd`/`vfsub`/`vfmul`/`vfdiv`, `vfclass`, `vfrec7`, `vfrsqrt7`, `vfsqrt`, `vfsgnj*`, `vfm*`/`vfnm*`, and widening `vfw*`.
- Dependencies/integration: requires RVV floating-point/vector support and exercises both scalar FP register interactions and vector-only FP ops, making it a central FP input file for `llvm-mca`.
- Risks/study notes: extremely repetitive manual coverage makes omissions or wrong scalar register classes plausible; approximation ops (`vfrec7`, `vfrsqrt7`) and move ops (`vfmv.*`) are included beside arithmetic, so this file is useful for checking whether the model distinguishes special FP datapaths.

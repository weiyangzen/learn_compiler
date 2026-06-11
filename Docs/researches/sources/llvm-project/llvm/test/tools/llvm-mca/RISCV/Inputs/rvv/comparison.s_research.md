# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/comparison.s

Source group: `group-007074-3ad115aa8796`
Grouped report: `Docs/researches/groups/group-007074-3ad115aa8796_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/comparison.s`
- Purpose: assembly input corpus for RVV comparison/mask-producing ops, grouped by comment and exhaustively repeated across visible `SEW`/`LMUL` combinations.
- Important symbols/config: every case is prefixed by `vsetvli x28, x0, e{8|16|32|64}, {mf8..m8}, tu, mu`; comparison families covered are `vmseq*`, `vmsle*`, `vmsleu*`, `vmsne*`, `vmsgt*`, `vmsgtu*`, `vmslt*`, `vmsltu*` with `vv`, `vx`, and where defined `vi` forms.
- Dependencies/integration: depends on RVV assembler syntax plus integer regs `x28`/`x30` and vector regs `v8`; as an `llvm-mca` input file, it supplies instruction mix coverage rather than assertions or harness logic.
- Risks/study notes: coverage is hand-enumerated and easy to desynchronize across op families; immediate coverage uses only `12`, so encoding-range edge cases are not exercised here; omissions of some `SEW`/`LMUL` pairs appear intentional but are not documented in-file.

# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32zacas-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32zacas-invalid.s`
Negative `zacas` test for nonzero address offsets, even-register requirements on RV32 `amocas.d`, and RV64-only `amocas.q`. Integration role is semantic validation for compare-and-swap forms that differ by XLEN and register pairing rules.

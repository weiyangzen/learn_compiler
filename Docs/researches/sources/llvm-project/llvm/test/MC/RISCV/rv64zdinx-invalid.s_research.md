# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zdinx-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zdinx-invalid.s`
Negative test for `Zdinx`, where floating-point data lives in integer registers. It rejects true FP register loads/stores and wrong register classes on `fcvt`/`fmv` forms, documenting the distinction between `D` and `Zdinx` front-end behavior.

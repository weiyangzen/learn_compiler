# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zfinx-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zfinx-invalid.s`
Negative test for `Zfinx`, rejecting float-register load/store syntax and wrong register classes on `fmv`/`fcvt` forms. It captures the core design of `Zfinx`: scalar FP operations reuse GPRs rather than the F register file.

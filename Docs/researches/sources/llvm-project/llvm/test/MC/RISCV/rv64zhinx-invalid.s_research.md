# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zhinx-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zhinx-invalid.s`
Negative test for `Zhinx`, mirroring `Zfinx/Zdinx` rules for half precision: no real FP-register loads/stores and no mixed register classes on `fmv`/`fcvt`. It also documents the diagnostic text emitted when `flh` requires `Zfh/Zfhmin/Zfbfmin`.

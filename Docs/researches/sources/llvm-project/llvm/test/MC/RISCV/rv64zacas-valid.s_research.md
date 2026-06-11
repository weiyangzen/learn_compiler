# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zacas-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zacas-valid.s`
Positive coverage for `amocas.d` and `amocas.q` on RV64 with all acquire/release suffixes, plus a deliberate `CHECK-ERROR` pass showing these mnemonics must fail without `+zacas`. Important study point: the file records that odd `rd/rs2` are allowed for `.d` but not for `.q`.

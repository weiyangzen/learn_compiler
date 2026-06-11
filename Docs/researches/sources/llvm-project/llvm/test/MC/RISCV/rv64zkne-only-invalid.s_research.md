# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zkne-only-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zkne-only-invalid.s`
Negative immediate-range test for `aes64ks1i` under `+zk`, `+zkn`, and `+zkne`, asserting the legal range `[0,10]`. This is useful because the same constraint should hold across extension supersets.

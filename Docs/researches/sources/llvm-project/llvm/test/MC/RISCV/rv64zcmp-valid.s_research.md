# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zcmp-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zcmp-valid.s`
Positive coverage for `Zcmp` compressed move/push/pop/popret/popretz encodings on RV64, including varied register-list lengths and stack deltas. Integration role is the standard-extension counterpart of the vendor `xqccmp` tests; risk is no semantic prologue/epilogue verification beyond encoding.

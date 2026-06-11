# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zksed-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zksed-invalid.s`
Negative test for SM4 instructions `sm4ed` and `sm4ks`, pinning their small immediate range `[0,3]` under `+zks/+zksed`. Coverage is only range validation, but that is the critical custom operand here.

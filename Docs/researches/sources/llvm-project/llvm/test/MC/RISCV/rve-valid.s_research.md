# Research: sources/llvm-project/llvm/test/MC/RISCV/rve-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rve-valid.s`
Basic acceptance test for the `E` profile, using only x0-x15 across core integer, branch, load/store, CSR, fence, and system instructions on RV32 and RV64. Its role is to prove the reduced register set still assembles correctly for the base ISA subset.

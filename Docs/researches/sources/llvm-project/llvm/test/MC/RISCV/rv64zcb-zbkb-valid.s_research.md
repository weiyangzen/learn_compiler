# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zcb-zbkb-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zcb-zbkb-valid.s`
Targeted compression test showing `packw s0, s0, zero` compresses to `c.zext.h` when `+zbb,+zbkb,+zcb` are enabled. Its role is to pin one cross-extension compression opportunity.

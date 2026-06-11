# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32zcmop-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32zcmop-invalid.s`
Negative `zcmop` parser test showing `c.mop.0` is unrecognized and `c.mop.1` rejects both register and immediate operands. It documents that the visible accepted operand surface is essentially empty for these spellings.

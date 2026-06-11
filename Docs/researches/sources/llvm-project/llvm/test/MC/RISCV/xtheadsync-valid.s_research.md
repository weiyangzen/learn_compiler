# Research: sources/llvm-project/llvm/test/MC/RISCV/xtheadsync-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xtheadsync-valid.s`
Positive encode/decode coverage for T-Head sync instructions on RV32/RV64. It includes the two-register `th.sfence.vmas` plus the zero-operand barrier variants `th.sync`, `th.sync.i`, `th.sync.is`, and `th.sync.s`. Integration role is opcode-table smoke coverage. Risk: no corner-case operand validation beyond the invalid file. Study note: the four zero-operand variants differ only by funct bits, which this file fixes via encoding checks.

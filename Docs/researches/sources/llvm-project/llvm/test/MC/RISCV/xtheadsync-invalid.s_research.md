# Research: sources/llvm-project/llvm/test/MC/RISCV/xtheadsync-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xtheadsync-invalid.s`
Negative tests for T-Head sync instructions. It checks that `th.sfence.vmas` needs two operands and that `th.sync`, `th.sync.s`, `th.sync.i`, and `th.sync.is` are zero-operand instructions. Integration role is parser diagnostics for `xtheadsync`. Risk: no feature-disabled behavior is covered. Study note: this is a compact mirror of the valid file’s zero-operand control instructions.

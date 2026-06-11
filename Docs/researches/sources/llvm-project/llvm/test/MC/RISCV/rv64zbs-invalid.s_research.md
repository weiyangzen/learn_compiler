# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zbs-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zbs-invalid.s`
Negative parser test for `Zbs`, primarily missing operands and immediate range `[0,63]` across `bclr/bset/binv/bext` and their immediate forms. It is broad in mnemonic count but shallow in semantics.

# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zba-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zba-invalid.s`
Invalid test for `Zba` word-address-generation instructions, centered on missing operands and `slli.uw` immediate range `[0,63]`. Coverage is small but locks down the special RV64-only shift-width constraint.

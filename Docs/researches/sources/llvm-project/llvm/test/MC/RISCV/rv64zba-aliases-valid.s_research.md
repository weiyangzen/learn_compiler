# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zba-aliases-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zba-aliases-valid.s`
Alias and `li`-materialization test for RV64 `Zba`, especially `zext.w` as `add.uw rd, rs, zero` and constant synthesis using `slli.uw`, `sh1add`, `sh2add`, `sh3add`. This is more than pure aliasing: it verifies assembler constant-lowering heuristics when `+zba` is enabled.

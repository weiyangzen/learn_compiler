# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zbb-aliases-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zbb-aliases-valid.s`
Alias test showing `ror` and `rorw` print canonically as `rori`/`roriw` when the shift count is immediate. This validates disassembler/assembler alias normalization for RV64 `Zbb`.

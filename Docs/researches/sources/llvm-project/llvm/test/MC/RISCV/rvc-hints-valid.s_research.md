# Research: sources/llvm-project/llvm/test/MC/RISCV/rvc-hints-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvc-hints-valid.s`
Positive hint-space coverage showing how noncanonical source forms (`c.addi x0, 7`, `c.slli64 x0`, `c.srli64 a1`) disassemble/print as canonical compressed hints. It exercises aliasing and encoding subtleties rather than ordinary semantics.

# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadmempair-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadmempair-invalid.s`
Negative test for T-Head paired memory operations `th.ldd`, `th.sdd`, `th.lwud`, `th.lwd`, `th.swd`. Important constraints are offset range `[0,3]`, fixed final operand constants (`3` or `4` depending on opcode), minimum operand count, and non-overlap of `rs1/rd1/rd2`; this documents custom structural validation beyond standard MC operand parsing.

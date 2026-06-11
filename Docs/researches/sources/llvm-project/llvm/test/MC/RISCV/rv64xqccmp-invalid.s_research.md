# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64xqccmp-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xqccmp-invalid.s`
Negative test for vendor extension `Xqccmp` compressed compare/push-pop forms on RV64. Important checks are operand class restrictions, `rs1 != rs2`, register-list validation, and stack-adjustment range/alignment diagnostics; it integrates the custom parser/validator layer and is valuable because many failures are syntax-structure specific rather than pure encoding failures.

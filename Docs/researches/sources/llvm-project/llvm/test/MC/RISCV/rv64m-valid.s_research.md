# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64m-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64m-valid.s`
Sanity test for RV64 `M` word operations: `mulw`, `divw`, `divuw`, `remw`, `remuw`. Dependencies are `llvm-mc`, `llvm-objdump`, and `+m`; it validates encoder and disassembler agreement, but risk coverage is narrow because no invalid operands, edge immediates, or alias behavior are tested.

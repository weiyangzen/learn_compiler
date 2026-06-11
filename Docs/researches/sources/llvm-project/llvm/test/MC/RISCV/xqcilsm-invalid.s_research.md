# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcilsm-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcilsm-invalid.s`
Negative tests for `xqcilsm` multiple load/store instructions. It checks address syntax, nonzero register requirements, exact operand counts, count/immediate range `[1,31]` where applicable, offset alignment/range `[0,124]` in 4-byte steps, and feature gating. Integration role is operand validation for this compact multiword memory extension. Risk: the semantic meaning of first/second register operands is not explained by the file, only validated structurally. Study note: `swm/lwm` take register endpoints, while `swmi/lwmi/setwmi` replace one endpoint with a count immediate.

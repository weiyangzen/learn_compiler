# Research: sources/llvm-project/llvm/test/TableGen/def-multiple-operands.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/def-multiple-operands.td`
Instr-info backend test for complex def operands. `Reg3Opnd` expands to three machine operands, and `InstA` uses it as one logical output plus one input; the generated `MCInstrDesc` must report `NumOperands = 4` and `NumDefs = 3`. This is directly ABI/backend relevant for operand indexing.

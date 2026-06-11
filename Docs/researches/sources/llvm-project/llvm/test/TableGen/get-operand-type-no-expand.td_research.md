# Research: sources/llvm-project/llvm/test/TableGen/get-operand-type-no-expand.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/get-operand-type-no-expand.td`
Instr-info backend test for `-instr-info-expand-mi-operand-info=0`. `ComplexOperand` uses `MIOperandInfo`, and `InstA` verifies that operand-type tables either expand to primitive suboperands or preserve complex operands as single entries depending on the flag. It directly affects machine-instr operand metadata consumers.

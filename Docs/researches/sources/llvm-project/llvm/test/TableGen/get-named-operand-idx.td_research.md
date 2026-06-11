# Research: sources/llvm-project/llvm/test/TableGen/get-named-operand-idx.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/get-named-operand-idx.td`
Instr-info backend test for named operand lookup tables. `InstBase` enables `UseNamedOperandTable`, and `InstA/B/C/D` verify global `OpName` enum construction, per-opcode instruction-index compression, and bidirectional name/index maps while skipping disabled records. This is important for assembler/disassembler/helpers that address operands symbolically.

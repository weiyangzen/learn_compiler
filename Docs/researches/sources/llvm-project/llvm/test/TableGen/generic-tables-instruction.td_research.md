# Research: sources/llvm-project/llvm/test/TableGen/generic-tables-instruction.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/generic-tables-instruction.td`
`-gen-searchable-tables` test where the primary key is `Instruction`. `MyInstr` and `MyInfoEntry` verify direct-index lookup for contiguous opcodes, binary search for non-contiguous ones, and contiguous `SearchIndex` optimization on another field. This is backend/tooling relevant because generated lookup strategy changes codegen shape.

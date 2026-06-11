# Research: sources/lttng-ust/src/lib/lttng-ust/bytecode.h

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/bytecode.h`
ABI-sensitive definitions for filter/capture bytecode instructions and immediate operand layouts. Important symbols are the packed operand structs (`field_ref`, `get_symbol`, literals, ops) and `enum bytecode_op`; risk/study note: opcode numbering is part of the runtime/tooling contract and must remain stable across compiler/interpreter/validator code.

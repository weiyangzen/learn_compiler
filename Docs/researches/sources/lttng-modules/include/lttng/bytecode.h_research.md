# Research: sources/lttng-modules/include/lttng/bytecode.h

Source group: `group-007303-6761360bc27f`
Grouped report: `Docs/researches/groups/group-007303-6761360bc27f_research.md`

## `sources/lttng-modules/include/lttng/bytecode.h`
- Describes the on-wire/in-memory format of LTTng filter bytecode instructions and operands.
- Small packed operand structs (`field_ref`, `get_symbol`, `get_index_u16`, `literal_numeric`, etc.) are paired with a large `enum bytecode_op` covering arithmetic, comparisons, string and glob matching, type casts, context/payload traversal, field loads, and returns.
- Comments state that offsets are absolute from the start of the bytecode. Instruction wrappers like `load_op`, `binary_op`, `logical_op`, and `return_op` define the minimal encoded instruction headers.
- Integration role is shared contract between bytecode producers, linkers, and the runtime interpreter referenced elsewhere in the subsystem.
- Risks/study notes: opcode numeric values and packed operand layouts are compatibility-sensitive. The enum also shows the evolution from simple field-ref loads to structured traversal (`GET_*_ROOT`, `GET_SYMBOL_FIELD`, `GET_INDEX_*`, `LOAD_FIELD_*`), which is a useful study path.

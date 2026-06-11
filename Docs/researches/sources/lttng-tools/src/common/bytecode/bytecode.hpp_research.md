# Research: sources/lttng-tools/src/common/bytecode/bytecode.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/bytecode/bytecode.hpp`
- Purpose: ABI/layout definition for the filter bytecode instruction set and builder API.
- Important symbols: packed operand structs (`field_ref`, `get_symbol`, `get_index_u64`, `logical_op`, etc.), `enum bytecode_op`, `struct lttng_bytecode_alloc`, push helper declarations, `bytecode_get_len()`.
- Dependencies/integration: includes `sessiond-comm.hpp` for `struct lttng_bytecode`; opcodes and packed layouts are binary-tooling relevant and consumed by other components that interpret serialized filters/capture bytecode.
- Risks/study notes: many offsets are absolute-from-bytecode-start and stored in narrow integer types; packed structs mean layout compatibility matters; zero-length `data[0]` flexible member style is deliberate C/C++ ABI detail.

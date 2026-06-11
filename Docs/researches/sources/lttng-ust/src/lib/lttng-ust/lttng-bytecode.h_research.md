# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-bytecode.h

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-bytecode.h`
- Purpose: shared ABI/internal definitions for bytecode runtime, interpreter/validator/specializer stacks, object typing, and interpreter output.
- Important symbols: `struct bytecode_runtime`, `enum entry_type`, `enum load_type`, `enum object_type`, `struct bytecode_get_index_data`, `struct vstack`, `struct estack`, `struct lttng_interpreter_output`, stack helpers/macros (`vstack_*`, `estack_*`), `BYTECODE_MAX_DATA_LEN`, `INTERPRETER_STACK_LEN`.
- Dependencies: `bytecode.h` for opcode/instruction structs, `lttng/ust-events.h` for type metadata, `events.h` for runtime/event structs, logging macros.
- Integration role: contract between all bytecode phases. `vstack` carries type information during validation/specialization; `estack` carries actual runtime values/pointers during interpretation.
- Risks: `estack_push/pop` macros rely on alias registers `ax/bx` and fixed dummy slots, so off-by-one bugs are easy if reused incorrectly; `INTERPRETER_STACK_LEN` is small and hard-coded; many helper macros assume assertions remain meaningful during development.
- Study notes: object typing separates pointer targets (`OBJECT_TYPE_*`) from register categories (`REG_*`); capture output supports integer, enum, double, string, sequence, and blob types.

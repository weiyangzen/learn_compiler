# Research: sources/lttng-modules/include/lttng/lttng-bytecode.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/lttng/lttng-bytecode.h`
Public/internal header for LTTng filter/capture bytecode validation, specialization, and interpretation. It defines runtime bytecode storage, validation and execution stacks, object typing, and interpreter output formats.
Important symbols are `bytecode_runtime`, `vstack`/`estack`, `bytecode_get_index_data`, and the interpreter entrypoints (`lttng_bytecode_validate*`, `lttng_bytecode_specialize`, `lttng_bytecode_interpret`). It depends directly on event metadata (`events.h`, `events-internal.h`) and generic bytecode op definitions. Risks are fixed stack sizes (`INTERPRETER_STACK_LEN`), mixed kernel/user pointer handling, and type-specialization correctness across arrays, sequences, variants, and enum containers.

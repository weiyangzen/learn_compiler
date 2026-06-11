# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-bytecode-validator.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-bytecode-validator.c`
- Purpose: structural and type-flow validator for incoming bytecode before specialization/execution.
- Important symbols: `bytecode_validate_overflow`, `validate_instruction_context`, `validate_instruction_all_contexts`, `validate_load`, `exec_insn`, `merge_point_add_check`, `merge_points_compare`, `lttng_bytecode_validate_load`, `lttng_bytecode_validate`.
- Dependencies: `lttng-bytecode.h` vstack model; `rculfhash.h` for merge-point tracking across short-circuit branches; `common/hash.h` for merge-point hashing; relocation string checks via `validate_get_symbol`.
- Integration role: first pass rejects malformed lengths, bad string immediates, unexpected specialized opcodes, invalid type combinations, backward jumps, and inconsistent stack state at logical merge points.
- Risks: validator intentionally accepts some dynamic/unknown typing, so later specialization/interpreter phases still need runtime checks; hash seed is process-global and lazily initialized, though use is single-threaded per comment; logical-flow correctness depends on merge-point bookkeeping being complete.
- Study notes: `validate_load` is stricter than full validation because it rejects already-specialized load/context ops on input; `exec_insn` symbolically executes bytecode to evolve the stack and to register merge points for `AND`/`OR`.

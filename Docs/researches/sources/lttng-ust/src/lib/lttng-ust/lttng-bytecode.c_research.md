# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-bytecode.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-bytecode.c`
- Purpose: bytecode linking/orchestration layer. It copies user-provided bytecode into runtime form, applies relocations, validates, specializes, and hooks the interpreter into event/enabler runtime lists.
- Important symbols: `opnames`/`lttng_bytecode_print_op`, `apply_field_reloc`, `apply_context_reloc`, `apply_reloc`, `link_bytecode`, `lttng_bytecode_sync_state`, `lttng_enabler_link_bytecode`, `lttng_free_event_filter_runtime`.
- Dependencies: event descriptors and context lists from `events.h`; validator/specializer/interpreter entry points from `lttng-bytecode.h`; app-context helper `lttng_ust_add_app_context_to_ctx_rcu`; RCU list operations.
- Integration role: central assembly pipeline for filter/capture programs attached to events. It also orders linked runtimes by `seqnum`.
- Risks: relocation logic only supports a narrow set of opcode kinds; field-offset computation is ABI-sensitive and depends on exact stack layout conventions; failed links are still inserted with `interpreter_func = lttng_bytecode_interpret_error`, so callers must tolerate runtimes that always fail.
- Study notes: relocation table layout is `uint16_t reloc_offset` plus NUL-terminated name strings starting at `bc.reloc_offset`; validation occurs twice, first on raw load ops and then on relocated code before specialization.

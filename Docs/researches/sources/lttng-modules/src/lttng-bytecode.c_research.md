# Research: sources/lttng-modules/src/lttng-bytecode.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-bytecode.c`
- Purpose: links filter/capture bytecode programs to concrete event layouts and static contexts, then validates/specializes runtimes before attaching them to an event/enabler instance.
- Important symbols: `opnames[]`/`lttng_bytecode_print_op()`, relocation helpers `apply_field_reloc()` and `apply_context_reloc()`, `link_bytecode()`, `lttng_enabler_link_bytecode()`, `lttng_bytecode_sync_state()`, `lttng_free_event_filter_runtime()`.
- Dependencies/integration: consumes `lttng_kernel_event_desc` field metadata, global `lttng_static_ctx`, validator/specializer/interpreter hooks from `lttng-bytecode.h`, and list ordering by `bc.seqnum`.
- Risks/study notes: relocation only supports scalar/string/bytewise array/sequence fields and rejects struct/variant; field offsets are synthesized as a packed runtime layout rather than C struct offsets; link failures still insert a runtime node but route execution to `lttng_bytecode_interpret_error`.

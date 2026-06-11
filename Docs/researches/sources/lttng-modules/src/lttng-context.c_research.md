# Research: sources/lttng-modules/src/lttng-context.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context.c`
- Purpose: owns generic context container management plus initialization of the global static `$ctx` set used by filters.
- Important symbols: global `lttng_static_ctx`, lookup helpers `lttng_kernel_find_context()` / `lttng_kernel_get_context_index()`, dynamic growth in `lttng_kernel_context_add_field()`, alignment computation `get_type_max_align()` / `lttng_context_update()`, lifecycle `lttng_context_init()` / `lttng_context_exit()`.
- Dependencies/integration: context appends call `init_type_enum_desc_sorted_entries()` on field types; `lttng_context_init()` eagerly registers a fixed set of built-in contexts, tolerating many optional failures with warnings.
- Risks/study notes: `largest_align` is computed from type metadata in bits then converted to bytes; static-context ordering matters because bytecode context relocation stores 16-bit field indexes.

# Research: sources/lttng-modules/src/lttng-context-callstack-stackwalk-impl.h

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-callstack-stackwalk-impl.h`
- Purpose: newer callstack context backend for `CONFIG_ARCH_STACKWALK` kernels using `stack_trace_save` / `stack_trace_save_user`.
- Important symbols: function pointers `save_func_kernel`/`save_func_user`, mode-specific `init_type*()`, `struct lttng_stack_trace`, `lttng_callstack_*` size/record helpers.
- Dependencies/integration: same ring-buffer nesting and per-CPU model as the legacy version, but stores only `{entries,nr_entries}` and gets counts directly from stackwalk helpers.
- Risks/study notes: `lttng_cs_set_init()` is empty because no embedded `struct stack_trace` needs setup; truncation marker semantics differ slightly from legacy code because full arrays imply incompleteness.

# Research: sources/lttng-modules/src/lttng-context-callstack-legacy-impl.h

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-callstack-legacy-impl.h`
- Purpose: legacy per-CPU callstack context implementation for kernels/architectures without common stackwalk infrastructure.
- Important symbols: `struct lttng_cs_dispatch`, `cs_types[]` with late-bound `save_stack_trace`/`save_stack_trace_user`, `stack_trace_context()`, `lttng_callstack_*_{get_size,record}`.
- Dependencies/integration: relies on `kallsyms_lookup_funcptr`, per-CPU storage sized by `RING_BUFFER_MAX_NESTING`, ring-buffer nesting state, and `wrapper_irq_ibt_*()` around stack capture.
- Risks/study notes: assumes preemption is disabled across size+record; guards against recursive user-callstack capture with `callstack_user_nesting`; arrays/sequences write a trailing `ULONG_MAX` only when truncated.

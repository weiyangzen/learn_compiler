# Research: sources/lttng-modules/src/lttng-context-callstack.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-callstack.c`
- Purpose: exposes callstack contexts as two event fields each: a length field plus a sequence field for kernel or user stacks.
- Important symbols: `field_data_create/free`, static `event_fields_kernel`/`event_fields_user`, `__lttng_add_callstack_generic()`, exported `lttng_add_callstack_to_ctx()`.
- Dependencies/integration: selects legacy vs stackwalk backend with `CONFIG_ARCH_STACKWALK`; appends two coordinated context fields sharing one `field_data` allocation and destroy hook.
- Risks/study notes: user callstack support is x86-only in this file; append error handling is careful to remove the first field if the second append fails.

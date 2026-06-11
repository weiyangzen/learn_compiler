# Research: sources/lttng-modules/include/lttng/tracepoint.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/lttng/tracepoint.h`
Small API for runtime tracepoint probe registration and global init/exit. It is the narrow abstraction between LTTng and kernel tracepoint plumbing.
Symbols are only `lttng_tracepoint_probe_register`, `lttng_tracepoint_probe_unregister`, `lttng_tracepoint_init`, and `lttng_tracepoint_exit`. Implementations are elsewhere, so this header mainly defines the external linkage surface.

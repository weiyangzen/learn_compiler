# Research: sources/lttng-ust/src/lib/lttng-ust/context-internal.h

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/context-internal.h`
Internal context-management API for the UST core. It declares creation, append, lookup, reset, and builtin-context attachment functions plus app-context/provider entry points; study note: the long list of `*_reset` and `lttng_add_*_to_ctx` functions maps directly to supported context fields.

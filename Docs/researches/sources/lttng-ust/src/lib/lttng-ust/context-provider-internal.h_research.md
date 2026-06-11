# Research: sources/lttng-ust/src/lib/lttng-ust/context-provider-internal.h

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/context-provider-internal.h`
Internal hook for setting event-notifier-group context providers. It exposes the callback trio (`get_size`, `record`, `get_value`) in the same shape used by other context-provider APIs; study note: this is a narrow bridge between generic context infrastructure and notifier-specific plumbing.

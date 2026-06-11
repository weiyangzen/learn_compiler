# Research: sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting-kernel.cpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting-kernel.cpp`
- Purpose: kernel-domain backend for event-notifier error accounting using a single kernel map-group/counter and a tracer-token-to-index table.
- Important symbols: file-scope `index_table`, `default_kernel_config`, `kernel_map_group`; `init()` seeds a signed-int-max index map configuration; `register_kernel_event_notifier_group()` attaches the map group to a kernel notifier group fd; `register_event_notifier()` allocates/reuses indices; `get_event_notifier_error_count()` reads and validates aggregated values.
- Dependencies: shared accounting utilities, map-channel configuration, kernel `modules::map_group`, trigger internal API, and optional globals.
- Integration role: provides the kernel half of the domain-dispatched accounting API in `event-notifier-error-accounting.cpp`.
- Risks: uses global singleton state; initialization order and single-instance assumptions are implicit; negative aggregated map values are treated as corruption/errors.
- Study notes: compare with the UST backend to see the simpler kernel ownership model: one map group instead of UID-scoped groups.

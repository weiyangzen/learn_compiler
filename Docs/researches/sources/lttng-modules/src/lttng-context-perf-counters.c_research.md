# Research: sources/lttng-modules/src/lttng-context-perf-counters.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-perf-counters.c`
- Purpose: integrates perf kernel counters as LTTng context fields, including per-CPU event creation and teardown.
- Important symbols: `perf_counter_record`, `lttng_add_perf_counter_to_ctx()`, destroy hook `lttng_destroy_perf_counter_ctx_field()`, CPU hotplug handlers (`cpuhp` or legacy notifier path).
- Dependencies/integration: allocates dynamic `event_field`, `perf_event_attr`, per-CPU `struct perf_event *` array, and hooks counter lifetime to CPU online/offline handling.
- Risks/study notes: creation path is version-split at kernel 4.10; records `0` before a counter exists or on perf error; append failure must unwind both perf objects and CPU-hotplug registrations carefully.

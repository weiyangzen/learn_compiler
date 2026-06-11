# Research: sources/lttng-tools/include/lttng/health.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/health.h`
Purpose: public API for querying daemon/component health. Important symbols: opaque `lttng_health` and `lttng_health_thread`, constructors for sessiond/consumerd/relayd health objects, query/state APIs, thread enumeration and per-thread inspection. Dependencies: export layer only. Integration role: consumer-side interface over the internal health protocol, allowing tooling to detect unhealthy threads in LTTng daemons. Risks/study notes: `lttng_health_query()` success only means the query transport worked; actual component state must be checked separately via `lttng_health_state()` and per-thread accessors.

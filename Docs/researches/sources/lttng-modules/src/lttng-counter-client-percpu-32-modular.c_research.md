# Research: sources/lttng-modules/src/lttng-counter-client-percpu-32-modular.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-counter-client-percpu-32-modular.c`
- Purpose: registers a modular counter transport implementing per-CPU, 32-bit, modular-arithmetic counters for event notifier/counter infrastructure.
- Important symbols: `client_config`, `counter_create/destroy/add/read/aggregate/clear`, `counter_hit()`, `lttng_counter_transport` named `"counter-per-cpu-32-modular"`.
- Dependencies/integration: wraps generic lib-counter API and LTTng channel-counter allocation; rejects dimension flags requesting explicit underflow/overflow tracking.
- Risks/study notes: only `LTTNG_EVENT_COUNTER_ACTION_INCREMENT` is implemented in `counter_hit()`; module init must call `wrapper_vmalloc_sync_mappings()` before transport registration.

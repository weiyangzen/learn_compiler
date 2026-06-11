# Research: sources/lttng-ust/src/common/counter-clients/percpu-32-modular.c

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/counter-clients/percpu-32-modular.c`
Purpose: concrete counter transport for per-CPU 32-bit modular arithmetic counters. It fixes a `lib_counter_config`, validates dimensions, creates/destroys `lib_counter` instances, maps event-counter hits to index increments, and registers a `lttng_counter_transport` named `"counter-per-cpu-32-modular"`. Integration role is one selectable backend in the counter subsystem. Risks: only increment actions are supported in `counter_hit`, and dimensions with overflow/underflow tracking flags are rejected at creation.

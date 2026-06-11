# Research: sources/lttng-modules/src/lib/counter/counter.c

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/src/lib/counter/counter.c`
Purpose: implements multidimensional counters with optional per-CPU and per-channel storage, overflow/underflow tracking, and aggregation APIs. Important symbols: `lttng_counter_create/destroy/read/aggregate/clear/get_*`, internal stride/layout helpers, and `lttng_counter_set_global_sum_step()` which validates storage width before encoding a configured global accumulation step. Dependencies/integration: depends on counter headers, percpu allocators, `wrapper/vmalloc.h`, and exports GPL symbols for other LTTng modules. Risks/study notes: hotplug handling is marked TODO and iterates `num_possible_cpus()`, error unwind assumes `free_percpu(NULL)` safety, and arithmetic/stride validation is careful but still worth checking for large dimension products.

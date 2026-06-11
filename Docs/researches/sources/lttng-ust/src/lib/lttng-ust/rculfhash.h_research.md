# Research: sources/lttng-ust/src/lib/lttng-ust/rculfhash.h

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/rculfhash.h`
Purpose: public API for the userspace RCU lock-free hash table. Important symbols: `struct lttng_ust_lfht_node`, `struct lttng_ust_lfht_iter`, `lttng_ust_lfht_*` operations, creation flags, MM backend vtable, iteration macros; deps: `pthread.h`, `urcu/compiler.h`, caller-supplied RCU flavor. Integration role: embeds nodes into caller objects and defines the concurrency contract that all readers/writers must be registered RCU readers; risk/study note: many functions are declared but not shown here (`count_nodes`, `resize`), and the header keeps compatibility/semantic documentation that is more detailed than the stripped implementation.

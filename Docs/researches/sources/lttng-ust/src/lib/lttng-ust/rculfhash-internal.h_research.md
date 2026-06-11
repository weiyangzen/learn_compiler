# Research: sources/lttng-ust/src/lib/lttng-ust/rculfhash-internal.h

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/rculfhash-internal.h`
Purpose: internal definitions for the lock-free RCU hash table implementation, especially opaque table state and debug/allocation helpers. Important symbols: `struct lttng_ust_lfht`, `dbg_printf`, `MAX_TABLE_ORDER`, `MAX_CHUNK_TABLE`, `poison_free`, `__default_alloc_lttng_ust_lfht`; deps: public `rculfhash.h`, pthreads, `common/utils.h`. Integration role: shared private contract between `rculfhash.c` and memory-management backends; risk/study note: fast-path fields are tightly layout-sensitive, and `assert()`-based allocation handling means OOM aborts in debug/assert-enabled builds.

# Research: sources/lttng-modules/src/lttng-tp-mempool.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/lttng-tp-mempool.c`
Implements a simple per-CPU fixed-size temporary buffer pool for tracepoint helpers. Each entry stores its owning CPU plus a `LTTNG_TP_MEMPOOL_BUF_SIZE` scratch buffer.

Important symbols:
`lttng_tp_mempool_init()` allocates per-CPU free lists and populates each with `LTTNG_TP_MEMPOOL_NR_BUF_PER_CPU` zeroed entries.
`lttng_tp_mempool_alloc()` removes the first local entry, zeros its buffer, and returns `entry->buf`.
`lttng_tp_mempool_free()` recovers the parent entry via `container_of()` and puts it back on the original CPU’s free list.

Dependencies and integration:
Relies on non-preemptible callers and per-CPU access (`smp_processor_id()`, `per_cpu_ptr()`); comments explicitly say interrupt probes do not use it.

Risks/study notes:
No locking at all: safe only if callers stay on-CPU and non-preemptible for alloc/free. `destroy()` reports leaks if fewer than the configured entries are back on the free list, useful for spotting lost scratch buffers. `alloc()` returns `NULL` on exhaustion instead of fallback allocation.

# Research: sources/lttng-modules/include/lttng/tp-mempool.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/lttng/tp-mempool.h`
Per-CPU fixed-size buffer pool API intended for tracepoint fast paths. It provides init/destroy plus simple alloc/free over a bounded pool.
Configuration is fixed by `LTTNG_TP_MEMPOOL_NR_BUF_PER_CPU` and `LTTNG_TP_MEMPOOL_BUF_SIZE`. The contract explicitly requires callers to prevent preemption/interrupt races while manipulating the per-CPU freelist. Main risk is concurrency misuse: there is no exclusive-access enforcement in the API itself.

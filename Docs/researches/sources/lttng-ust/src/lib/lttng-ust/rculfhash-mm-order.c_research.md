# Research: sources/lttng-ust/src/lib/lttng-ust/rculfhash-mm-order.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/rculfhash-mm-order.c`
Purpose: order-table bucket allocator where each hash-order level gets its own separately allocated bucket array. Important symbols: backend functions plus `lttng_ust_fls_ulong`-based `bucket_at`, exported `lttng_ust_lfht_mm_order`; deps: `rculfhash-internal.h`, `common/utils.h`. Integration role: fallback/default backend when mmap is unsuitable, especially 32-bit or effectively unbounded tables; risk/study note: lookup math depends on split-ordered indexing correctness, so the `order` calculation is a key study point.

# Research: sources/lttng-ust/src/lib/lttng-ust/rculfhash-mm-chunk.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/rculfhash-mm-chunk.c`
Purpose: chunk-backed bucket allocator for the RCU LF hash table. Important symbols: `lttng_ust_lfht_alloc_bucket_table`, `lttng_ust_lfht_free_bucket_table`, `bucket_at`, `alloc_lttng_ust_lfht`, exported backend `lttng_ust_lfht_mm_chunk`; deps: `rculfhash-internal.h`. Integration role: one selectable `lttng_ust_lfht_mm_type` backend trading large contiguous tables for fixed-size chunk arrays; risk/study note: sizing depends on `min_nr_alloc_buckets` and `MAX_CHUNK_TABLE`, so mis-sizing increases pointer table footprint or chunk count.

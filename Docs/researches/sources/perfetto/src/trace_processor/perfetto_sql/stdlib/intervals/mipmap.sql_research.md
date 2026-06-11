# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/intervals/mipmap.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/intervals/mipmap.sql`
Purpose: builds coarse “mipmap” representations by bucketizing intervals and picking the dominant group per bucket.

Important symbols/configuration: `_mipmap_bucket_metadata` computes per-partition range and bucket count; `_mipmap_buckets_table` recursively generates fixed-size buckets; `_mipmap_merged` intersects source slices with buckets, ranks `group_hash` by overlap duration, then merges adjacent buckets with same dominant group into larger intervals.

Dependencies: includes `intervals.intersect`; expects source slices with IDs, partition column, `ts`, `dur`, and `group_hash`.

Integration role: downsampling/compression helper for large interval visualizations or summaries.

Risks/study notes: recursive bucket generation can be expensive for long spans/small buckets; dominance is overlap-duration-based with tie-breaks on earliest original ts and `group_hash`; bucketized output is approximate and may bias toward long-lived slices.

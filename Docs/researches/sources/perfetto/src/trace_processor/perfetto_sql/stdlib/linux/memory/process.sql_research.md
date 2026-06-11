# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/memory/process.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/memory/process.sql`
Purpose: constructs combined per-process RSS and swap timelines.

Important symbols/configuration: `_anon_rss`, `_file_rss`, `_shmem_rss`, `_swap` filter `_all_counters_per_process` by metric name; chained `SPAN_OUTER_JOIN`s align them by `upid`; `_memory_rss_and_swap_per_process_table` casts values; public `memory_rss_and_swap_per_process` computes `rss`, `anon_rss_and_swap`, and `rss_and_swap` using selective `coalesce`.

Dependencies: `linux.memory.general`, `SPAN_OUTER_JOIN`, `process`.

Integration role: primary process memory timeline surface for downstream analysis.

Risks/study notes: coalescing only `shmem_rss` and `swap` intentionally treats missing anon/file RSS as meaningful nulls, so some aggregates remain null; quality depends on span join alignment of asynchronously updated counters.

# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/memory/high_watermark.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/memory/high_watermark.sql`
Purpose: compute per-process RSS high watermark over time.

Important symbols/configuration: builds `with_rss` from `_memory_rss_and_swap_per_process_table`, then `high_watermark_as_counter` uses a window `max(rss) OVER (PARTITION BY upid ORDER BY ts)` and feeds fake `track_id = upid` rows into `counter_leading_intervals!`; final view joins `process` for names/pids.

Dependencies: `counters.intervals`, `linux.memory.process`.

Integration role: turns per-process RSS into a monotonic high-watermark timeline.

Risks/study notes: “id”/“track_id” are explicitly hacked to satisfy counter macro schema; correctness depends on one logical stream per `upid`.

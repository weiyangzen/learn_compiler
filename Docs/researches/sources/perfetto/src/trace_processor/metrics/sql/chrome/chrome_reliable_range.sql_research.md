# Research: sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_reliable_range.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_reliable_range.sql`
- Purpose: estimates the trustworthy time range for Chrome thread data in a trace.
- Important symbols: `_extract_int_metadata`, `chrome_event_stats_per_thread`, percentile cutoffs for count/rate, `chrome_reliable_range_per_thread`, `chrome_processes_with_missing_main`, `chrome_processes_data_loss_free_period`, final `chrome_reliable_range`.
- Dependencies/integration: uses slice-based thread activity, metadata ROI packet, and `experimental_missing_chrome_processes`; produces both start timestamp and a human-readable limiting reason.
- Risks/study notes: heuristic by design; thread inclusion depends on 25p/75p cutoffs; a missing Browser/Renderer/Gpu main thread zeros trust for the whole trace.

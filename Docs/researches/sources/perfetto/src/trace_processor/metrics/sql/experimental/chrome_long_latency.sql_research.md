# Research: sources/perfetto/src/trace_processor/metrics/sql/experimental/chrome_long_latency.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/experimental/chrome_long_latency.sql`
- Purpose: reports `EventLatency` slices longer than 100ms, grouped by presentation time and process.
- Important symbols: `long_eventlatency_slice`, `long_latency_with_upid`, `long_latency_with_process_info`, final proto output.
- Dependencies/integration: reads `debug.event` from slice args and joins via `process_track`.
- Risks/study notes: “long latency” is defined strictly as `dur > 100000000`; coalescing by `(ts, process.pid)` can merge distinct long events finishing simultaneously.

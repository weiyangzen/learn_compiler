# Research: sources/perfetto/src/trace_processor/metrics/sql/experimental/reported_by_page.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/experimental/reported_by_page.sql`
- Purpose: computes page-reported timings such as `viewable`, `interactive`, and benchmark duration relative to navigation markers.
- Important symbols: `page_reported_events`, `page_reported_durations`, `reported_by_page_output`.
- Dependencies/integration: reads `blink.user_timing` slices and matches by `debug.data.navigationId`.
- Risks/study notes: benchmark end is measured from the latest benchmark begin, while other markers are measured from `navigationStart`; the SQL assumes well-formed marker ordering.

# Research: sources/perfetto/src/trace_processor/metrics/sql/android/startup/launches_maxsdk28.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/startup/launches_maxsdk28.sql`
- Purpose: populates launch rows for API 28-and-below traces from `launching_events`.
- Important symbols: `INSERT INTO launches(id, ts, ts_end, dur, package, launch_type)` using `ROW_NUMBER() OVER(ORDER BY ts)`; `launch_type` is forced `NULL`.
- Dependencies/integration: depends on a preexisting `launches` target and `launching_events`; this is part of SDK-specific launch reconstruction.
- Risks/study notes: hot starts are explicitly unsupported here; visible subset shows `launches.sql` as a view, so this script clearly relies on a separate pipeline/context where `launches` is insertable.

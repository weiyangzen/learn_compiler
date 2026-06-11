# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/startups.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/startups.sql`
Purpose: derives Chrome startup events and launch causes.

Important symbols/configuration: `_startup_start_events` coalesces `Startup.ActivityStart` and `Startup.TimeToFirstVisibleContent2` keyed by `startup.activity_id` and `browser_upid`; `_launch_causes` extracts `startup.launch_cause`; `chrome_startups` assigns synthetic IDs via `row_number()` ordered by startup time.

Dependencies: `thread_slice`, `process_slice`, `extract_arg`.

Integration role: surfaces one startup table even when only partial startup instrumentation exists.

Risks/study notes: `UNION ALL` plus later `DISTINCT` cleans duplicated activity IDs but still trusts argument consistency; if both start and visible-content slices are missing for an activity, it never appears.

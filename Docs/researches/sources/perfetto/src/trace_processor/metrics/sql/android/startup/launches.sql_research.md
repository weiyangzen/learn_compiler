# Research: sources/perfetto/src/trace_processor/metrics/sql/android/startup/launches.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/startup/launches.sql`
- Purpose: compatibility wrapper exposing legacy launch-named views over the standard-library startup tables.
- Important symbols: `launches`, `launch_processes`, `launch_threads`, `launching_events`; `launch_id` and `launch_type` are aliases over `startup_id` / `startup_type`.
- Dependencies/integration: imports `android.startup.startups`; intended to keep older metrics querying legacy names while the implementation migrated.
- Risks/study notes: comment says deprecation is imminent; this file is read-only view plumbing, so any scripts expecting writable `launches` must run in a different context.

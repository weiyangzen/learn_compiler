# Research: sources/perfetto/src/trace_processor/metrics/sql/android/startup/launches_minsdk29.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/startup/launches_minsdk29.sql`
- Purpose: reconstructs successful launches on API 29+ by partitioning traces between intent-start markers and intersecting those windows with launching events.
- Important symbols: `activity_intent_received`, `activity_intent_recv_spans`, `launch_partitions`, `activity_intent_launch_successful`; final `INSERT INTO launches(...)`.
- Dependencies/integration: uses `slice`, `launching_events`, `trace_end()` and SQL window functions; refines coarse trace partitions into launch spans.
- Risks/study notes: success is inferred from marker presence inside a partition, not directly from the launching event itself; package source is taken from start-side data because finish-side package names are unreliable.

# Research: sources/perfetto/src/trace_processor/metrics/sql/trace_metadata.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/trace_metadata.sql`
- Purpose: packages general trace metadata, Android build info, trigger info, suspend count, and error/data-loss counts into one proto.
- Important symbols: imports `android.suspend`; `trace_metadata_output` with many scalar subqueries over `metadata`, `sched`, `track`/`slice`, `stats`, and `android_suspend_state`.
- Dependencies/integration: top-level trace descriptor metric suitable for UI or reporting layers.
- Risks/study notes: most fields are `LIMIT 1` lookups, so duplicate metadata entries are silently collapsed.

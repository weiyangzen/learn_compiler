# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/version.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/version.sql`
Purpose: returns the Android SDK version from trace metadata. Key symbol: `_android_sdk_version`. Integration role: small but important switch used by startup detection to choose the right algorithm when explicit version metadata exists. Risks/study: if metadata is absent, callers must rely on secondary heuristics, as `startups.sql` does.

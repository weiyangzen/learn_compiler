# Research: sources/perfetto/src/trace_processor/metrics/sql/android/startup/android_app_process_starts.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/startup/android_app_process_starts.sql`
- Purpose: emits `android_app_process_starts_output`, a proto metric summarizing all app process starts plus two filtered cohorts: `reason = "broadcast"` and `reason = "service"`.
- Important symbols: `INCLUDE PERFETTO MODULE android.app_process_starts`; repeated use of `AndroidAppProcessStartsMetric_ProcessStart(...)` over `android_app_process_starts`.
- Dependencies/integration: pure formatting layer over the imported `android_app_process_starts` table/view; downstream consumers get a ready-to-serialize metric proto.
- Risks/study notes: the row projection is duplicated three times; only broadcast/service subsets are broken out; filter semantics depend entirely on exact `reason` strings.

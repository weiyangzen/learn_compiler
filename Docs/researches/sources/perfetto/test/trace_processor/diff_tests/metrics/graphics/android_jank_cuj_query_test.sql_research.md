# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/android_jank_cuj_query_test.sql

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/android_jank_cuj_query_test.sql`
Purpose: SQL-side integration test for querying correlated jank causes after running `android/android_jank_cuj.sql`. Important symbols: materialized views over `android_jank_cuj_slice` / `android_jank_cuj_sf_slice`, helper functions `android_jank_correlate_frame_slice` and `android_jank_correlate_frame_slice_impl`, and final `UNION ALL` over per-query aggregate tables. Dependencies/integration: assumes metric-created tables/views exist and exercises both app-thread and SF-thread correlation paths. Risks/study notes: table/function names are hard contract points; this file is useful for understanding extension/query APIs exposed by the metric, not just its final proto.

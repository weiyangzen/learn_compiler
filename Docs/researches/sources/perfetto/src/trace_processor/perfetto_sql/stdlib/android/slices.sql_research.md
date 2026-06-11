# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/slices.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/slices.sql`
Purpose: standardizes noisy Android slice names for aggregation. Key symbols: `_remove_lambda_name`, `_standardize_wakelock_slice_name`, `_standardize_vsync_slice_name`, `android_standardize_slice_name`. Integration role: this is a normalization layer many analyses can call before grouping by slice name. Risks/study: behavior is a long ordered `CASE` over known patterns, so new platform naming variants require maintenance and rule ordering matters.

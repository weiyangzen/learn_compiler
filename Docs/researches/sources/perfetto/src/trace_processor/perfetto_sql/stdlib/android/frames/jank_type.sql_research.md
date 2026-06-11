# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/frames/jank_type.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/frames/jank_type.sql`
Purpose: classifies frame jank-type strings into SurfaceFlinger/app/missed-frame categories. Important symbols: functions `android_is_sf_jank_type`, `android_is_app_jank_type`, `android_is_missed_frame_type`. Deps: none beyond SQL string matching. Integration role: tiny helper library for downstream metrics/filtering. Risks/study notes: matching is text-based against display values and will drift if producer strings change.

# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/bitmaps.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/bitmaps.sql`
Purpose: derives per-process bitmap memory/count interval tables and a joined counter view. Important symbols: macro `_android_bitmap_counter_macro`, tables `android_bitmap_memory`, `android_bitmap_count`, `android_bitmap_counters_per_process`. Deps: `counters.intervals`, `intervals.intersect`, process/process_counter tracks. Integration role: standardizes “Bitmap Memory” and “Bitmap Count” atrace counters. Risks/study notes: comment notes timestamps for paired counters are slightly skewed, so interval intersection can create intermediate fragments; availability depends on `view` atrace category.

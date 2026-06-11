# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/startup/startup_mipmap.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/startup/startup_mipmap.sql`
Purpose: creates 1 ms bucketed mipmap summaries of startup activity by combining flattened slices and thread states. Key symbols: `_mipmap_startup`, `_mipmap_flat_slice_thread_states_and_slices`, `_mipmap_startup_slice`, `_mipmap_startup_buckets_1ms`, `_mipmap_startup_slices_with_ids`, `_android_startup_mipmap_1ms`; dependencies are `intervals.mipmap`, `android.startup.startups`, `android.process_metadata`, `intervals.intersect`, `slices.flat_slices`, `sched.states`. Integration role: supplies compact, dominant-event startup timelines suitable for zoomable visualizations or coarse comparisons. Risks/study: grouping is hash-based on a subset of fields, so distinct slices with the same hash inputs collapse intentionally.

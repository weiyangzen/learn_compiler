# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/garbage_collection.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/garbage_collection.sql`
Purpose: builds a rich GC analysis stack: GC event extraction, heap correlation, thread-state cost breakdown, startup overlap, and per-process/device summary efficiency stats. Important symbols: `_gc_slice`, `_gc_heap_counter`, `_gc_slice_with_final_heap`, `_gc_slice_heap`, `android_garbage_collection_events`, `_gc_stats_window`, `_gc_heap_allocated`, `_gc_during_android_startup`, `_gc_heap_utilization`, `_android_garbage_collection_process_stats`, `_android_garbage_collection_stats`. Deps: `android.startup.startups`, `intervals.intersect`, `slices.with_context`, span joins, heap counters, thread states. Integration role: comprehensive Android GC telemetry layer. Risks/study notes: many steps are heuristic or best-effort (GC naming, compaction pairing, final heap inference, startup overlap), and efficiency formulas can become unstable when denominators are near zero.

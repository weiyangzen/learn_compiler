# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/binder_breakdown.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/binder_breakdown.sql`
Purpose: attributes Binder client/server latency intervals to higher-level reasons by flattening descendant slices and intersecting them with thread states. Important symbols: macro `_binder_flatten_descendants`, function `_binder_reason`, tables `android_binder_server_breakdown`, `android_binder_client_breakdown`, combined `android_binder_client_server_breakdown`. Deps: `android.binder`, `intervals.overlap`, `intervals.intersect`, `slices.with_context`, span joins. Integration role: second-layer diagnostic view atop `android_binder_txns`. Risks/study notes: reason classification is priority-ordered and string-match based, macro assumes specific root slice names, and combined client/server attribution chooses server if present, which may hide concurrent client causes.

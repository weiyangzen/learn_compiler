# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/binder.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/binder.sql`
Purpose: comprehensive Binder transaction modeling, including sync/async correlation, OOM score lookup, process metadata enrichment, thread-state breakdown foundations, and graph-producing functions. Important symbols: `_binder_txn_merged`, `_oom_score` plus index, `_sync_binder_metrics_by_txn`, `_async_binder_metrics_by_txn`, public `android_binder_txns`, graph functions `android_binder_outgoing_graph`, `android_binder_incoming_graph`, `android_binder_graph`. Deps: `android.process_metadata`, `android.suspend`, `slices.flow`, base slice/flow/process/thread/thread_state tables, span joins, experimental profiling functions. Integration role: central Binder abstraction reused by breakdowns and blocking-call analysis. Risks/study notes: query is complex and performance-sensitive (explicit `MATERIALIZED` comment), relies on slice/flow naming and nested-slice heuristics to detect “broken” transactions, and async AIDL inference is order-based.

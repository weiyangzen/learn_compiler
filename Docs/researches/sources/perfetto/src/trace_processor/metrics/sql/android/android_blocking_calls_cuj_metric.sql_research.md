# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_blocking_calls_cuj_metric.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_blocking_calls_cuj_metric.sql`
Purpose: scopes critical blocking-call slices to CUJ windows and reports aggregated blocking-call stats per CUJ.

Important symbols/configuration: `RUN_METRIC('android/process_metadata.sql')`; includes slices/binder/blocking-call/render-thread/CUJ modules; creates `blocking_call_slices_scoped_to_cujs` and `android_blocking_calls_cuj_calls`; output nests blocking-call summaries under each CUJ.

Dependencies/integration: hinges on `_android_critical_blocking_calls`, `android_jank_latency_cujs`, `_render_thread_per_process`, and `process_metadata_proto`.

Risks: slice trimming and overlap join duplicate a slice across multiple overlapping CUJs by design; only UI/render thread slices are kept.

Study notes: this metric is about attribution logic more than raw aggregation.

# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/gpu/work_period.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/gpu/work_period.sql`
Purpose: exposes metadata tracks for GPU work-period ftrace events. Important symbols: `android_gpu_work_period_track` and extraction of `uid`, `ugpu`, `gpu` from `dimension_arg_set_id`. Deps: `track`, `extract_arg`, `machine`; integration role: schema-normalization layer for consumers that want to join work-period events by track. Risks/study notes: this file only models tracks, not event slices/counters, and relies on tracepoint-specific dimension args being present.

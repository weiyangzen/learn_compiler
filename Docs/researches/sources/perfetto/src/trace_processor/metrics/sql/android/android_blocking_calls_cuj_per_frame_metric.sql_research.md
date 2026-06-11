# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_blocking_calls_cuj_per_frame_metric.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_blocking_calls_cuj_per_frame_metric.sql`
Purpose: computes blocking-call mean/max count and duration per frame within CUJs.

Important symbols/configuration: imports frame-blocking-call and CUJ modules; `android_blocking_calls_cuj_per_frame_calls` aggregates by CUJ name, call name, and frame; output groups blocking-call per-frame stats under each distinct CUJ/process pair.

Dependencies/integration: uses `_blocking_calls_frame_cuj`, `_android_distinct_frames_in_cuj`, `android_sysui_jank_cujs`, and process metadata.

Risks: aggregation is by `cuj_name` rather than CUJ id, so multiple CUJ instances collapse together intentionally; subquery `GROUP BY b.cuj_name` inside repeated output may hide per-call multiplicity expectations.

Study notes: complements the previous CUJ metric by normalizing against frame count.

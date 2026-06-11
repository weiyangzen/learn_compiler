# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_frame_timeline_metric.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_frame_timeline_metric.sql`
Purpose: summarizes frame timeline jank globally and per process, including per-jank-type breakdowns and weighted missed-frame metrics.

Important symbols/configuration: recursive CTE `split_jank_type` tokenizes comma-separated jank types; `android_frame_timeline_metric_per_process`, `per_jank_type_metric`, and `per_process_jank_type_metric` feed final `AndroidFrameTimelineMetric`.

Dependencies/integration: depends on `actual_frame_timeline_slice`, `process`, and `process_metadata`; also expects `dur`, `present_type`, `jank_type`, and `jank_score` semantics from frame timeline data.

Risks: recursive string split assumes delimiter `", "`; dropped-frame durations are nulled out intentionally, affecting percentiles and averages.

Study notes: key metric for frame-timeline-based jank analysis; compare with CUJ metric for a more scoped view.

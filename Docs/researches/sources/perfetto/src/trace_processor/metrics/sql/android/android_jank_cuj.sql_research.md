# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_jank_cuj.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_jank_cuj.sql`
Purpose: emits detailed per-CUJ jank metrics with counter-based, trace-based, and frame-timeline-based summaries plus frame lists.

Important symbols/configuration: runs `android/jank/android_jank_cuj_init.sql`; includes CUJ base/frame-counter modules; output combines CUJ rows, boundaries, layer names, counter metrics, trace metrics, timeline metrics, frame lists, and SF-only frame lists.

Dependencies/integration: depends on many helper tables such as `android_jank_cuj`, `android_jank_cuj_frame`, `android_jank_cuj_frame_timeline`, `android_jank_cuj_counter_metrics`, boundary and layer tables, and `process_metadata_proto`.

Risks: multiple competing metrics views for the same CUJ can diverge; boundary fallback `COALESCE(boundary.ts, cuj.ts)` changes reported CUJ extent semantics.

Study notes: major consumer-facing jank metric; compare with `android_frame_timeline_metric.sql` for broader frame-level aggregation.

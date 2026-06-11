# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/frame_times_metric_test.sql

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/frame_times_metric_test.sql`
- Purpose: basic SQL diff test for `experimental/frame_times.sql`.
- Important configuration: runs the metric then selects all rows from `AvgSurfaceFps`.
- Dependencies/integration: directly exercises an experimental metric output table rather than a proto metric.
- Risks/study notes: minimal test surface; failures here likely reflect table-shape or FPS-calculation changes.

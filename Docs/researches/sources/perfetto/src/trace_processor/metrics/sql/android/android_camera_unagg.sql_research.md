# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_camera_unagg.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_camera_unagg.sql`
Purpose: exposes raw per-span camera memory values as an unaggregated metric.

Important symbols/configuration: runs `android/android_camera.sql` first to reuse `rss_and_dma_all_camera_span`; outputs repeated raw value rows.

Dependencies/integration: tightly coupled to the prior metric’s intermediate view.

Risks: if the aggregated metric changes internal view names, this file breaks.

Study notes: good example of metric-on-metric reuse via `RUN_METRIC`.

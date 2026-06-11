# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_camera.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_camera.sql`
Purpose: computes camera memory statistics from Pixel-specific camera memory spans.

Important symbols/configuration: includes `pixel.camera`; creates `rss_and_dma_all_camera_span` and weighted-average stats view; outputs `AndroidCameraMetric_Counter`.

Dependencies/integration: relies entirely on `pixel_camera_memory_span`.

Risks: hardware/vendor specificity is explicit; average math uses `dur/1e3` to avoid integer issues per comment.

Study notes: demonstrates weighted averages over span tables.

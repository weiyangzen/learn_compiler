# Research: sources/perfetto/protos/perfetto/metrics/android/surfaceflinger.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/surfaceflinger.proto`
Purpose: reports frame-miss and GPU-wait behavior for SurfaceFlinger, globally and per display. Key symbols: top-level missed-frame counters/rates, GPU invocation and waiting duration metrics, and nested `MetricsPerDisplay`. Dependencies/integration: registered as `TraceMetrics.android_surfaceflinger`. Risks/study notes: rates are derived values with no encoded denominator fields, so reproducibility depends on producer logic; display IDs are strings, which helps flexibility but weakens structural validation.

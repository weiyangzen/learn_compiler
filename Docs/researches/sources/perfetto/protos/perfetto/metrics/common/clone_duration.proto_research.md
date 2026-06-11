# Research: sources/perfetto/protos/perfetto/metrics/common/clone_duration.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/common/clone_duration.proto`
Purpose: stores clone duration measurements broken down by buffer index/ID. Key symbols: `CloneDuration.ByBuffer` with `buffer` and `duration_ns`; top-level repeated `by_buffer`. Dependencies/integration: imported into `metrics.proto` and exposed as `TraceMetrics.clone_duration`. Risks/study notes: very compact schema with no global summary or timestamp context, so interpretation depends entirely on the producer’s definition of “buffer”.

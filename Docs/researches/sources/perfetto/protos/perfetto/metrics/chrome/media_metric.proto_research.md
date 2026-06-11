# Research: sources/perfetto/protos/perfetto/metrics/chrome/media_metric.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/chrome/media_metric.proto`
Purpose: Chrome media playback benchmark metric ported from Catapult. Key symbols: repeated distributions for time-to-play, dropped-frame count, buffering, roughness, freezing, seek time, and pipeline seek time, all with custom unit annotations. Dependencies/integration: imports `custom_options.proto`; exposed as extension `media_metric`. Risks/study notes: repeated scalar fields encode sample sets rather than aggregates; dynamic histogram names from the original TBMv2 are flattened here, so some fidelity is intentionally lost.

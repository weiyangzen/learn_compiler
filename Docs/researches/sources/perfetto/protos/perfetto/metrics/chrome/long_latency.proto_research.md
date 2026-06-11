# Research: sources/perfetto/protos/perfetto/metrics/chrome/long_latency.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/chrome/long_latency.proto`
Purpose: lists frames associated with long-latency input events. Key symbols: `ChromeLongLatency.LongLatency` with ending timestamp, `event_type`, `process_name`, and `pid`. Dependencies/integration: extension `chrome_long_latency`. Risks/study notes: event causality is summarized into a single row per long-latency item, so deeper attribution must come from trace slices or other metrics.

# Research: sources/perfetto/protos/perfetto/metrics/chrome/dropped_frames.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/chrome/dropped_frames.proto`
Purpose: captures timestamped dropped-frame events for Chrome processes. Key symbols: `ChromeDroppedFrames.DroppedFrame` with `ts`, `process_name`, and `pid`. Dependencies/integration: exposed as extension `chrome_dropped_frames`. Risks/study notes: very small schema means no explicit cause/severity; it is event-oriented and likely meant to be correlated with richer jank metrics elsewhere.

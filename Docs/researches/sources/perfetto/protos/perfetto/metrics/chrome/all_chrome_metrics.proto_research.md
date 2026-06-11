# Research: sources/perfetto/protos/perfetto/metrics/chrome/all_chrome_metrics.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/chrome/all_chrome_metrics.proto`
Purpose: extension registry that plugs Chrome-specific metrics into `TraceMetrics`. Key symbols: `extend TraceMetrics` with extension field numbers `1001` through `1019` for Chrome metric messages such as `FrameTimes`, `ScrollJank`, `ChromeScrollJankV3`, and hash/name lists. Dependencies/integration: imports `metrics.proto` plus all listed Chrome metric protos; relies on `TraceMetrics`’ declared Chrome extension range `1001 to 2000`. Risks/study notes: extension numbers are compatibility-critical; comments show prior removals/reservations, so field reuse is off-limits.

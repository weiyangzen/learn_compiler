# Research: sources/perfetto/protos/perfetto/metrics/chrome/reported_by_page.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/chrome/reported_by_page.proto`
Purpose: stores page-reported benchmark timings such as viewable/interactive/benchmark duration. Key symbols: repeated `time_to_viewable`, `time_to_interactive`, `benchmark_time`, all decorated with custom `unit` options. Dependencies/integration: imports `custom_options.proto`; exposed as extension `reported_by_page`. Risks/study notes: repeated doubles imply multiple observations; semantics depend on specific telemetry events named in comments.

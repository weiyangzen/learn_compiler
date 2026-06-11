# Research: sources/perfetto/protos/perfetto/metrics/chrome/scroll_jank.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/chrome/scroll_jank.proto`
Purpose: older aggregate Chrome scroll-jank metric. Key symbols: percentage, total/processing/janky durations, scroll update counts, and jank budget, all with unit annotations. Dependencies/integration: imports `custom_options.proto`; exposed as extension `scroll_jank`. Risks/study notes: this is summary-only and superseded in richness by `scroll_jank_v3`; consumers should not expect per-scroll or per-cause details here.

# Research: sources/perfetto/protos/perfetto/metrics/chrome/touch_jank.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/chrome/touch_jank.proto`
Purpose: touch-gesture analog of the older scroll-jank aggregate metric. Key symbols: touch jank percentage, total/processing/janky durations, update counts, and budget with unit annotations. Dependencies/integration: imports `custom_options.proto`; exposed as extension `touch_jank`. Risks/study notes: summary-only and structurally parallel to `scroll_jank`, which suggests shared consumer code but also duplicated maintenance.

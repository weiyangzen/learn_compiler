# Research: sources/perfetto/protos/perfetto/metrics/chrome/histogram_summaries.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/chrome/histogram_summaries.proto`
Purpose: summarizes Chrome histogram events statistically rather than exposing raw hashes only. Key symbols: `HistogramSummary` (`name`, `mean`, `count`, `sum`, `max`, `p90`, `p50`) and container `ChromeHistogramSummaries`. Dependencies/integration: exported via the Chrome extension registry. Risks/study notes: summary statistics are integer-valued and lossy; comments contain minor spelling issues but the field intent is clear.

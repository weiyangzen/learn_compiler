# Research: sources/perfetto/protos/perfetto/metrics/chrome/performance_mark_hashes.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/chrome/performance_mark_hashes.proto`
Purpose: exports hashed site/mark identifiers for Chrome performance marks. Key symbols: `ChromePerformanceMarkHashes` with repeated `site_hash` and `mark_hash`. Dependencies/integration: extension `chrome_performance_mark_hashes`. Risks/study notes: the two repeated lists are not structurally paired, so consumers should not assume positional relationships unless producer documentation guarantees them.

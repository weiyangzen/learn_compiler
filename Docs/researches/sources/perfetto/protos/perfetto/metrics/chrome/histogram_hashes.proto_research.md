# Research: sources/perfetto/protos/perfetto/metrics/chrome/histogram_hashes.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/chrome/histogram_hashes.proto`
Purpose: exports raw Chrome histogram hashes seen in trace events. Key symbols: `ChromeHistogramHashes` with repeated `hash`. Dependencies/integration: extension `chrome_histogram_hashes`; intended for external translation-table workflows per comments. Risks/study notes: hashes are opaque without an external dictionary, so this schema is useful mainly as an intermediate artifact.

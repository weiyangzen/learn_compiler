# Research: sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_histogram_hashes.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_histogram_hashes.sql`
- Purpose: emits all `chrome_histogram_sample.name_hash` values as a proto repeated field.
- Important symbols: `chrome_histogram_hashes_output`; ordered `RepeatedField(int_value)` from `args`.
- Dependencies/integration: minimal aggregation-free output metric for hashed histogram names.
- Risks/study notes: no deduplication; output volume grows with raw sample count, not unique histograms.

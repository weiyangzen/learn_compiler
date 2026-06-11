# Research: sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_performance_mark_hashes.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_performance_mark_hashes.sql`
- Purpose: exports hashed performance-mark site IDs and mark IDs from args.
- Important symbols: `chrome_performance_mark_hashes_output`; separate repeated fields for `site_hash` and `mark_hash`.
- Dependencies/integration: direct read from `args`; likely supports privacy-preserving performance-mark analysis.
- Risks/study notes: fields are emitted independently, so tuple relationships between site and mark hashes are not preserved in output.

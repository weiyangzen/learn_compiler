# Research: sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_study_hashes.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_study_hashes.sql`
- Purpose: emits `chrome_trigger.name_hash` values as a repeated proto field.
- Important symbols: `chrome_study_hashes_output`.
- Dependencies/integration: direct `args` scan; likely for experiment/study attribution.
- Risks/study notes: like other hash dump metrics, it preserves raw occurrences, not unique values.

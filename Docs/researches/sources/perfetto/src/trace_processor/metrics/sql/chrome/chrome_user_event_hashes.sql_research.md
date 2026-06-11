# Research: sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_user_event_hashes.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_user_event_hashes.sql`
- Purpose: exports hashed Chrome user event action IDs.
- Important symbols: `chrome_user_event_hashes_output`; repeated `chrome_user_event.action_hash`.
- Dependencies/integration: raw `args`-to-proto bridge.
- Risks/study notes: no event context or deduplication is preserved.

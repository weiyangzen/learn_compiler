# Research: sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_event_metadata.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_event_metadata.sql`
- Purpose: extracts selected metadata from `chrome_event.metadata` trace events into simple name/value rows.
- Important symbols: `metadata(arg_set_id)` CTE over `__intrinsic_chrome_raw`; one branch for `os-name`, one branch expanding `trace-config.included_categories` via `json_each`.
- Dependencies/integration: relies on Chrome raw events and JSON extraction; acts as a small normalized metadata view.
- Risks/study notes: TODO explicitly says field extraction is incomplete; values can be multi-row for `trace-category`.

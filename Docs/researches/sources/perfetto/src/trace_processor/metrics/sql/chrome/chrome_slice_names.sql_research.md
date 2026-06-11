# Research: sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_slice_names.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_slice_names.sql`
- Purpose: emits all distinct slice names plus Chrome Play Store version codes from metadata.
- Important symbols: `chrome_slice_names_output`; repeated version codes from `metadata` and repeated distinct `slice.name`.
- Dependencies/integration: simple inventory/debug metric for Chrome traces.
- Risks/study notes: slice-name list can be very large; no Chrome-process filtering is applied.

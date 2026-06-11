# Research: sources/perfetto/ui/src/components/widgets/duration.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/duration.ts`
- Purpose: Mithril widget rendering a duration value with a popup menu for copy and formatting preferences.
- Key symbols: `DurationWidget`, `formatDuration()`, `PopupMenu`, `TimestampFormatMenuItem`, `DurationPrecisionMenuItem`.
- Integration: depends on trace-level timeline settings and is reused anywhere durations appear in widget/table/detail rendering.
- Risks / study notes: special-cases `dur === -1n` as “Did not end”; menu mutates trace preferences directly, so rendering assumes surrounding state reacts to those mutations.

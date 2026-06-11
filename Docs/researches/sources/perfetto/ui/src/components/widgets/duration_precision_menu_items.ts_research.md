# Research: sources/perfetto/ui/src/components/widgets/duration_precision_menu_items.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/duration_precision_menu_items.ts`
- Purpose: nested menu controlling `trace.timeline.durationPrecision`.
- Key symbols: `DurationPrecisionMenuItem`, internal `durationPrecisionHasEffect()`, and enum checks against `TimestampFormat`.
- Integration: used inside duration popup menus; writes directly to `trace.timeline.durationPrecision`.
- Risks / study notes: precision is disabled for some timestamp formats rather than hidden, so UX depends on tooltip/title clarity; supported formats are hard-coded in a switch.

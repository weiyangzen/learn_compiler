# Research: sources/perfetto/ui/src/public/selection.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/selection.ts`
- Purpose: central public model for all selection types plus the selection manager and area-selection tabs.
- Important symbols: `Selection`, `TrackEventSelection`, `TrackSelection`, `AreaSelection`, `SelectionManager`, `areaSelectionsEqual`.
- Integration role: connects timeline selection, scrolling, SQL-event resolution, aggregation tabs, and selection-aware plugins.
- Risks: `areaSelectionsEqual` only compares `start`, `end`, and `trackUris`, not resolved `tracks`; callers must understand that equivalence definition.

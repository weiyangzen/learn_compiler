# Research: sources/perfetto/ui/src/public/minimap.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/minimap.ts`
- Purpose: public contracts for minimap content providers.
- Important symbols: `MinimapCell`, `MinimapRow`, `MinimapContentProvider`, `MinimapManager`.
- Integration role: allows multiple providers to contribute summarized load data over a requested time span/resolution.
- Risk/study note: no caching or composition rules are defined here beyond provider priority.

# Research: sources/perfetto/ui/src/components/tracks/add_debug_track_menu.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/tracks/add_debug_track_menu.ts`
- Purpose: popup form for mapping query-result columns into new debug slice or counter tracks.
- Important symbols: `AddDebugTrackMenu`, `chooseDefaultColumn()`, `ConfigurationOptions`, `createTracks()`, slice/counter-specific option renderers.
- Dependencies/integration: uses form widgets, `addDebugSliceTrack()`, `addDebugCounterTrack()`, and available query columns passed in from calling tabs/panels.
- Risks/study notes: column defaulting is heuristic (exact name or `_suffix` match); empty track names are allowed; duration may default to literal `'0'` so slice tracks can be created from point events without a `dur` column.

# Research: sources/perfetto/ui/src/components/tracks/track_data.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/tracks/track_data.ts`
- Purpose: tiny shared shape for track fetch results.
- Important symbols/config: `LIMIT = 10000`; `TrackData` contains `start`, `end`, `resolution`, `length`.
- Dependencies: only base time types.
- Integration role: legacy/common contract for controllers/fetchers in this area.
- Risks: comment notes intended refactor into `TrackController`; current standalone constant/interface may encourage loose coupling and duplicated semantics.
- Study notes: this file is purely declarative; no logic.

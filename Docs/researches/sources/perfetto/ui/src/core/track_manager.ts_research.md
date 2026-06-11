# Research: sources/perfetto/ui/src/core/track_manager.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/track_manager.ts`
- Purpose: track registry, overlay registry, filter state, and crash containment wrapper for track rendering.
- Important symbols/config: `TrackManagerImpl`, `TrackWrapper`, `TrackFilterState`, `trackMatchesFilter`, `scrollToTrackNodeId`.
- Dependencies/integration: foundational for rendering, search, selection, scrolling, and workspace interactions. `TrackWrapperImpl` catches render exceptions and suppresses further renders for that track.
- Risks/study notes: track wrapper containment avoids whole-UI crashes but can permanently hide a broken track until reload. Filtering supports free-text plus named criteria predicates. `scrollToTrackNodeId` is a cross-module handoff used by scroll helper and track panel rendering.

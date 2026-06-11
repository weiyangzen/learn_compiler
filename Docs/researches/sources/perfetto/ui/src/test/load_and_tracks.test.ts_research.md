# Research: sources/perfetto/ui/src/test/load_and_tracks.test.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/test/load_and_tracks.test.ts`
- Purpose: Broad smoke/regression coverage for core viewer flows: loading, info page navigation, omnibox search, marking, track expand/collapse, and pinning.
- Important symbols/config: Serial shared page; helper methods `navigate`, `searchSlice`, `resetFocus`, `pinTrackUsingShellBtn`; keyboard shortcuts `f`, `F`, `M`; repeated screenshots of timeline/drawer.
- Dependencies/integration/risk: High integration value because it spans routing, search, details panel, keyboard handling, and track shell actions; also high brittleness because it depends on exact text, hotkeys, and timing after rapid clicking.

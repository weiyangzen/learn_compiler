# Research: sources/perfetto/ui/src/core/track_manager_unittest.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/track_manager_unittest.ts`
- Purpose: verifies wrapped-track behavior, especially crash containment and wrapper reuse.
- Important symbols/config: mocked renderer/track, dummy render context, assertions around `getWrappedTrack`.
- Dependencies/integration: tests the wrapper layer rather than broader track/filter/overlay logic.
- Risks/study notes: no coverage for overlays, filtering, or `scrollToTrackNodeId`.

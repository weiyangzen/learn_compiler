# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_timeline_track.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_timeline_track.ts`
- Purpose: renderer for the scroll timeline model with classification-based colors.
- Important symbols: fixed color constants, `toColorScheme()`, `createScrollTimelineTrack(trace)`, dataset schema including `classification` and `depth`.
- Dependencies/integration: uses `SCROLL_TIMELINE_TRACK`, `ScrollTimelineDetailsPanel`, `JANK_COLOR`, and default slice colorizer for step slices.
- Risks/study notes: top-level update color depends on highest-priority classification chosen in the model, not on composite labels alone.

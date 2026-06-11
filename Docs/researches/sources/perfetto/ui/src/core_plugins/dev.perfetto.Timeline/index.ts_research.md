# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/index.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/index.ts`
- Purpose: plugin entrypoint for the main timeline page. It registers settings/feature flags, the `/viewer` page, and the sidebar link.
- Important symbols/config: `TimelinePlugin.id`, `minimapFlag`, track height setting registration via `TRACK_MIN_HEIGHT_SETTING`, shell width clamp constants, and `TimelinePage` with minimap/header/track tree composition.
- Dependencies/integration: ties together Mithril components (`TabPanel`, `TimelineHeader`, `TrackTreeView`, `Minimap`), global app settings/feature flags, workspace state, and `KeyboardNavigationHandler` for WASD pan/zoom.
- Risks/study notes: page state such as `timelineBounds` and `pinnedTracksHeight` is local to the component; pinned resize logic queries DOM directly and assumes the element exists. Track-shell resizing mutates global CSS constants and schedules full redraws.

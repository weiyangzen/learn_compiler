# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/track_tree_view.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/track_tree_view.ts`
- Purpose: the main track tree/timeline canvas host. It renders hierarchical track shells in the DOM, draws grid/tracks/overlays on the virtual canvas, and owns high-level timeline interactions including area selection and snapping.
- Important symbols/config: feature flags `virtualTrackScrolling` and `webglRendering`; `cssColorToRgba` cache; `TrackTreeViewAttrs`; DOM/canvas split in `view`; interaction update logic; helpers `findTrackAtY`, `findTracksInRect`, `InProgressAreaSelection`, `InProgressHandleDrag`.
- Dependencies/integration: central integration point for `TrackView`, `VirtualOverlayCanvas`, `ZonedInteractionHandler`, `renderFlows`, note/selection/timeline state, overlays, performance stats, and renderer/WebGL APIs.
- Risks/study notes: virtual scrolling deliberately redraws Mithril when the floating canvas rect changes. Snap-to-track depends on renderer-provided `getSnapPoint`. Gridlines are rendered through the slice shader as thin rectangles, which is efficient but couples grid drawing to renderer behavior.

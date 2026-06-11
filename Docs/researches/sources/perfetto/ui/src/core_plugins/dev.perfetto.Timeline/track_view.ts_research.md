# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/track_view.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/track_view.ts`
- Purpose: per-track adapter that renders a `TrackShell` plus delegates canvas drawing to the underlying track renderer.
- Important symbols/config: `TRACK_MIN_HEIGHT_SETTING`, `getTrackHeight`, `TrackView`, `renderDOM`, `drawCanvas`, area-selection highlighting, perf-stat overlay, and `TrackPopupMenu`.
- Dependencies/integration: bridges workspace `TrackNode`, track manager wrappers, renderer datasets/settings/tooltips, `TrackShell`, workspaces, selection, modal helpers, and time scaling.
- Risks/study notes: summary tracks skip data drawing when expanded. Track drag-and-drop reorders via workspace tree operations and reports errors in modal dialogs. Popup details expose renderer SQL query text if available, useful for reverse-engineering data provenance.

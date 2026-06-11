# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/time_selection_panel.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/time_selection_panel.ts`
- Purpose: header subpanel for current hover timestamp, selected spans, instant-event markers, and selected span notes.
- Important symbols/config: helper drawers `drawHBar`, `drawIBar`, `drawMarker`; `TimeSelectionPanel.renderPanel`, `renderHover`, `renderSpan`, `renderInstantEvent`, `stringifyTimestamp`.
- Dependencies/integration: reads `trace.timeline.selectedSpan`, current selection kinds (`area`, `track_event`, note), hover cursor time, and timestamp formatting settings.
- Risks/study notes: hover labels outside the visible bounds show relative distance arrows rather than absolute timestamps. `drawIBar` uses `bounds.width` in a fillRect height slot, which works only because the panel is short and square-ish enough; worth rechecking if refactoring.

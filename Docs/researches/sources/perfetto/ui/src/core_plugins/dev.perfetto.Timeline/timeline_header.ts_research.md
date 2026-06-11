# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/timeline_header.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/timeline_header.ts`
- Purpose: composite timeline header that stacks axis/selection/notes/tickmark panels and wires pointer-wheel interactions over the whole header area.
- Important symbols/config: `TimelineHeaderAttrs`, local `Panel` interface, fixed panel list (`TimeAxisPanel`, `TimeSelectionPanel`, `NotesPanel`, `TickmarkPanel`), and `drawCanvas()` interaction setup.
- Dependencies/integration: built on `VirtualOverlayCanvas`, `ZonedInteractionHandler`, `TimeScale`, shared timeline interactions, and selection APIs.
- Risks/study notes: `onTimelineBoundsChange` uses header canvas width to report the usable timeline rect to the parent for keyboard zoom/pan anchoring. Area selection is defined both here and in the track tree; semantics are similar but independent.

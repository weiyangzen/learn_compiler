# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/timeline_interactions.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/timeline_interactions.ts`
- Purpose: reusable `ZonedInteractionHandler` zone factories for shift-drag panning and mouse-wheel navigation.
- Important symbols/config: `WHEEL_ZOOM_SPEED`, `shiftDragPanInteraction`, and `wheelNavigationInteraction`.
- Dependencies/integration: parameterized by `TraceImpl`, `Rect2D`, and `TimeScale`; reused by both header and track canvas.
- Risks/study notes: wheel zoom only happens with `ctrlKey`; vertical wheel without Ctrl is ignored rather than zooming by default. Horizontal-vs-vertical behavior is chosen by absolute delta comparison.

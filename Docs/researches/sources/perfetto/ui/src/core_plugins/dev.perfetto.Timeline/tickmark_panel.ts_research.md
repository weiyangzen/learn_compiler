# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/tickmark_panel.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/tickmark_panel.ts`
- Purpose: very small header strip combining major tick lines with search overview markers.
- Important symbols/config: `TickmarkPanel.height = 5`, `trackTraceMap` `WeakMap` cache, and `renderTrack`.
- Dependencies/integration: shares `SearchOverviewTrack` per `TraceImpl` lifetime, uses gridline helpers and `TimeScale`, and is mounted by `TimelineHeader`.
- Risks/study notes: cache design avoids recreating expensive search overview state when switching pages, but disposal is tied to `TraceImpl` GC rather than panel teardown.

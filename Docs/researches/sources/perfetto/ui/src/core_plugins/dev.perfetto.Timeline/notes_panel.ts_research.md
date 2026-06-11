# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/notes_panel.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/notes_panel.ts`
- Purpose: header subpanel for note markers, note previews, and click-to-create/select note interactions.
- Important symbols/config: flag glyph constants, `toSummary`, `NotesPanel.height = 20`, `drawAreaMarker`, `drawFlag`, `hitTestNote`, and hover/click handlers that update `hoveredNoteTimestamp`.
- Dependencies/integration: depends on `TimelineToolbar`, `TimeScale`, `raf`, `trace.notes`, `trace.selection`, timeline hovered-preview state, and gridline helpers for major vertical guides.
- Risks/study notes: drag-vs-click debouncing is very simple (`mouseDragging` boolean) and may be sensitive to event ordering. Span-note visibility logic ignores the case where viewport is fully inside the span, which is called out by TODO.

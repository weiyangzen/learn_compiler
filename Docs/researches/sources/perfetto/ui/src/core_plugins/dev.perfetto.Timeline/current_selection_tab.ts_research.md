# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/current_selection_tab.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/current_selection_tab.ts`
- Purpose: renders the “current selection” tab for empty, track, track-event, area, and note selections, with fade transitions between loading and loaded states.
- Important symbols/config: `CurrentSelectionTab` delegates by `selection.kind`; area selections render registered sub-tabs sorted by descending priority and keep all tab contents mounted behind `Gate`; `FadeIn`/`FadeOut` plus `FadeContext` implement a 50 ms transition around loading changes.
- Dependencies/integration/risks: depends on `TraceImpl.selection`, details panels, tabs registry, note editor, tree/grid widgets, and `raf.scheduleFullRedraw()`. Risks: track-event details rely on an external cached details panel “and hope it's the right one”; area-tab rendering calls every tab’s `render()` before gating visibility, so heavy hidden tabs may still do work.

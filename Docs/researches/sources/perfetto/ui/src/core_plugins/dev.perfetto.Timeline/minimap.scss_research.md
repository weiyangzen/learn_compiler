# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/minimap.scss

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/minimap.scss`
- Purpose: styling for the timeline overview/minimap, especially selection overlays and draggable brushes.
- Important symbols/config: local Sass vars `$minimap-height` and `$header-height`; classes `pf-minimap__shade`, `__selection-area`, `__drag-handle`, `__brush`, `__brush-line`, and `__brush-handlebar`.
- Dependencies/integration: consumed by `minimap.ts` and imported through `styles.scss`; uses CSS custom properties for theme colors.
- Risks/study notes: layout depends on fixed header/minimap heights matching `minimap.ts` constants. Z-index comments indicate coupling with `VirtualOverlayCanvas` stacking.

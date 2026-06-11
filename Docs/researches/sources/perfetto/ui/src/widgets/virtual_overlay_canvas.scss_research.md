# Research: sources/perfetto/ui/src/widgets/virtual_overlay_canvas.scss

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/perfetto/ui/src/widgets/virtual_overlay_canvas.scss`
Purpose: SCSS for overlay-canvas layout; key selectors are `.pf-virtual-overlay-canvas__content` and `__canvas-container`. Dependencies: consumed by the TS component via side-effect import; integration role is to make the content container positioning context and the overlay canvas absolute/fill-size with `pointer-events: none`. Risks/study notes: CSS is intentionally minimal, so stacking/z-index concerns are delegated to DOM order and parent styles.

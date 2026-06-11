# Research: sources/perfetto/ui/src/widgets/grid.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/grid.scss`
- Purpose: full styling system for grid/table presentation, header cells, body cells, virtualization puck, resize handles, and drag-reorder indicators.
- Key symbols/config: `.pf-grid`, `.pf-grid-header-cell`, `.pf-grid-cell`, `.pf-grid__cell-container`, resize handle and drag-over pseudo-elements, plus alignment/wrap/nullish/hint modifiers.
- Dependencies/integration: matches markup from `Grid`, `GridHeaderCell`, and `GridCell`; uses CSS custom props for column widths and padding.
- Risks/study: many hover-only controls are hidden/shown through class conventions (`pf-visible-on-hover`, `pf-visible-on-row-hover`), so DOM/class consistency is critical.

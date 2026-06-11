# Research: sources/perfetto/ui/src/widgets/grid.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/grid.ts`
- Purpose: low-level tabular layout component with optional virtualization, autosizing, manual resizing, copy-as-TSV, and column drag-reordering.
- Key symbols: `GridHeaderCell`, `GridCell`, `GridColumn`, `PartialRowData`, `GridAttrs`, `Grid`, `measureColumns()`, `maybeAutosizeColumns()`, `renderVirtualizedGridBody()`, and grid-level drag state.
- Dependencies/integration: uses `VirtualScrollHelper`, `PopupMenu/MenuItem`, `Button`, `PopupPosition`, `classNames`, and several utilities; companion SCSS defines most behavior.
- Risks/study: grid is intentionally presentation-only, so callers must supply `GridHeaderCell`/`GridCell` markup themselves; autosizing clones the whole grid DOM for measurement, which is convenient but potentially expensive on large/complex grids.

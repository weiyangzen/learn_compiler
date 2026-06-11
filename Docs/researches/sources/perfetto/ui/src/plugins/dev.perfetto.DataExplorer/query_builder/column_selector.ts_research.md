# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/column_selector.ts

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/column_selector.ts`
- Purpose: reusable checkbox-based column selection widget with optional drag reordering and optional extra per-row controls.
- Important symbols/configuration: `ColumnSelectorAttrs`, `ColumnSelector` component, `draggable`, `renderExtra`, `emptyState`.
- Dependencies/integration: uses `ColumnInfo`, `Button`, `Checkbox`, and `DraggableItem`; intended to replace duplicated column-selection UI across nodes like modify/union/join.
- Behavior: supports select-all/deselect-all, checkbox toggles, optional drag reorder via splice, and an empty-state override when no columns exist.
- Risks: component mutates via shallow copies only; consumers must treat returned arrays as source of truth. Drag reorder assumes stable index semantics.
- Study notes: layout/styling is intentionally tied to existing modify-columns CSS classes (`.pf-modify-columns-content`, `.pf-column-list`).

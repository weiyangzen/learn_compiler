# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/widgets.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/widgets.ts`
- Purpose: shared Mithril UI primitives for Data Explorer query-builder screens: action buttons, list items, inline forms, warning modals, empty/error states, and a resizable SQL editor.
- Important symbols:
  `RoundActionButton`, `ResultsPanelEmptyState`, `ListItem`, `DraggableItem`, `IssueList`, `TableDescription`, `InlineEditList<T>`, `InlineField`, `showWarningModal`, `showStateOverwriteWarning`, `showExportWarning`, `ResizableSqlEditor`.
- Dependencies: heavily composes Perfetto widget layer (`Button`, `TextInput`, `PopupMultiSelect`, `Editor`, `ResizeHandle`, `Callout`, `Tooltip`, `modal`) plus Data Explorer types (`QueryNode`, `NodeModifySection`, `SqlTable`).
- Integration role: this is the reusable presentation toolkit for node modify panels and results UX; `createErrorSections()` bridges node runtime issues into UI sections.
- Risks:
  `InlineEditList` mutates the passed `items` array before cloning, so callers relying on strict immutability may observe transient mutation.
  `ListItem` keyboard activation always runs `actions?.[0]`, not `onclick`, which can diverge from mouse behavior.
  `ResizableSqlEditor` initializes DOM height to `400px` but internal `editorHeight` starts at `0` until resize starts; behavior depends on `onResizeStart` firing before `onResize`.
  Several callbacks use non-null assertions on DOM refs.
- Study notes: `OutlinedField` infers select-vs-input from whether children exist; `showWarningModal` resolves `false` on both cancel and close; `ResultsPanelEmptyState` is a custom wrapper distinct from generic `EmptyState`.

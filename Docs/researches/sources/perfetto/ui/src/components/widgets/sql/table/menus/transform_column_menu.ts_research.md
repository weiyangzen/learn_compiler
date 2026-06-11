# Research: sources/perfetto/ui/src/components/widgets/sql/table/menus/transform_column_menu.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table/menus/transform_column_menu.ts`
- Purpose: defines user-facing column transforms that wrap a `TableColumn` in derived SQL expressions or specialized renderers, with menu UI for parameter entry and edit/undo.
- Important symbols: `TRANSFORMS` registry encodes `apply`, `parameters`, and `requiredType`; `fromExpression` converts SQL-expression transforms into `createTableColumn` outputs; `TransformColumn` delegates almost all behavior to `args.transformed` while preserving source/metadata for undo/edit; `ConfigureTransformMenu` validates parameter inputs and applies defaults.
- Dependencies/integration: type-gates transforms via `PerfettoSqlTypes` and `typesEqual`; `print_args` returns `PrintArgsColumn`; `renderTransformColumnMenu` inserts submenu items into table header menus and calls `state.addColumn(...)` at the selected position.
- Risks/study notes: string parameters are interpolated directly into SQL fragments (`regexp_extract`, `GLOB`, `substr`) without visible escaping; transform edit UI stores local param state keyed only by parameter count; only exact type matches are accepted, so compatible-but-not-equal SQL types will not expose transforms.

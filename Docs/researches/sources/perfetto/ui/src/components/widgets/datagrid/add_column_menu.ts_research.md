# Research: sources/perfetto/ui/src/components/widgets/datagrid/add_column_menu.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/add_column_menu.ts`
Purpose: Builds schema-driven menus for adding visible columns or pivot aggregates, including recursive schema refs and parameterized-key discovery. Important symbols: `buildAddColumnMenuFromSchema`, `ParameterizedColumnSubmenu`, `ColumnMenu`, aggregate helpers `getAggregateFunctionsForColumnType`, `buildAggregateColumnMenuFromSchema`, `AggregateMenu`; parameterized keys are fetched lazily via `DataSource.useParameterKeys` and filtered with `FuzzyFinder`. Dependencies/integration: tightly coupled to `SchemaRegistry`/`DataSource`/grid `model` types and shared `MenuItem`, `TextInput`, `Icon`, `EmptyState` widgets. Risks/study notes: recursion is depth-limited to 5 to prevent self-reference loops; “custom key” paths are accepted from user text without further validation here; aggregate availability is a UI policy based on schema type metadata, not backend capability introspection.

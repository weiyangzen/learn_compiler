# Research: sources/perfetto/ui/src/components/widgets/datagrid/export_utils_unittest.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/export_utils_unittest.ts`
Purpose: Tests export utility formatting and escaping behavior. Important coverage: `defaultValueFormatter` for scalar/null/blob values, TSV header/data rendering plus tab/newline escaping, JSON pretty-print/object naming, and Markdown escaping for pipes/backslashes/newlines. Dependencies/integration: targets pure helpers from `export_utils.ts`. Risks/study notes: tests validate representative edge cases but do not cover schema-driven `formatRows`/`buildColumnNames` or duplicate-column-name behavior.

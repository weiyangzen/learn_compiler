# Research: sources/perfetto/ui/src/components/widgets/datagrid/export_utils.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/export_utils.ts`
Purpose: Formatting helpers that convert rows into exportable TSV/JSON/Markdown and apply schema-aware cell formatters. Important symbols: `defaultValueFormatter`, `formatAsTSV`, `formatAsJSON`, `formatAsMarkdown`, `formatRows`, `buildColumnNames`; TSV/Markdown explicitly sanitize tabs, pipes, and newlines, while JSON rekeys objects to display names. Dependencies/integration: consumed by `datagrid.ts` export paths and unit-tested in `export_utils_unittest.ts`; schema lookup uses `getColumnInfo`. Risks/study notes: JSON export is lossy with respect to original types because everything is stringified before serialization; duplicate display names could collide in JSON object keys.

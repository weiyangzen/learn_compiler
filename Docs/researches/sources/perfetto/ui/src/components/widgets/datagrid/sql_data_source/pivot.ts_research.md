# Research: sources/perfetto/ui/src/components/widgets/datagrid/sql_data_source/pivot.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/sql_data_source/pivot.ts`
- Purpose: thin strategy wrapper selecting between flat group-by and hierarchical rollup-tree pivot implementations.
- Key symbols: `SQLDataSourcePivot`, `flat`, `tree`, `groupDisplay === 'flat'`.
- Integration: called by `SQLDataSource`; summaries follow tree or flat implementation depending on display mode, while `exportData()` always delegates to flat export.
- Risks / study notes: exporting ignores tree expansion/collapse state by design because it always uses flat grouped data; callers need to understand that tree display is a presentation mode, not a distinct export format.

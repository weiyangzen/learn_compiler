# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/sample_data.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/sample_data.ts`
- Purpose: exports a large static `languages` array for demos/tests in the widgets page area.
- Important symbols: records have `id`, `lang`, `year`, `creator`, `typing`, `execution`.
- Dependencies/integration: no imports; pure data module.
- Risks/study notes: no declared type, so consumers infer a wide object-array type. Good seed data for grids/selects/search demos; correctness of historical language metadata is not validated here.

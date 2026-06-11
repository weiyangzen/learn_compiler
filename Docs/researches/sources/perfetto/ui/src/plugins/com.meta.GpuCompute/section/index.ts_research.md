# Research: sources/perfetto/ui/src/plugins/com.meta.GpuCompute/section/index.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/section/index.ts`
Purpose: declarative registry/model for GPU metric sections and well-known metrics. Key symbols: `MetricRowDecl`, `TableDecl`, `Section`, `isTableVisible()`, and `SectionRegistry` methods for registration, aggregation lookup, prompts, and well-known metric roles. Dependencies/integration: drives query-building, visibility rules, table rendering, toolbar metric resolution, and analysis prompts. Risks/study notes: duplicate row IDs across sections are not validated; `getCounterAggregations()` is last-write-wins; visibility requires all `required` rows in a table to exist.

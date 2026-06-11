# Research: sources/perfetto/ui/src/plugins/com.meta.GpuCompute/humanize.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/humanize.ts`
Purpose: unit conversion and human-readable formatting for GPU metric rows and baseline comparisons. Key symbols: `humanizeRow()`, `humanizeSections()`, `adjustSeconds()`, `adjustCount()`, `adjustBytes()`, `unitInfo()`, and `convertUnit()`. Dependencies/integration: used by the details view and toolbar to scale seconds/bytes/hz-like units and reconcile baseline units. Risks/study notes: matching is strict on literal unit strings; unsupported units collapse to `other`; thresholds use `>` rather than `>=`, so exact boundaries stay in the smaller unit.

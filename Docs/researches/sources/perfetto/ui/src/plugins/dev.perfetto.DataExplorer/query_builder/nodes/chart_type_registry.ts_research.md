# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/chart_type_registry.ts

Source group: `group-007593-5c5d0f8b3fce`
Grouped report: `Docs/researches/groups/group-007593-5c5d0f8b3fce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/chart_type_registry.ts`
Purpose: declarative registry for supported visualization/chart types and their UI/data capabilities.

Important symbols/configuration:
- `ChartTypeDefinition` encodes metadata:
  - identity (`type`, `label`, `icon`),
  - capability flags (`supportsAggregation`, `supportsBinning`, `requiresNumericDimension`, `supportsYColumn`, `supportsGroupColumn`, `supportsSizeColumn`),
  - picker labels and description.
- `CHART_TYPES` lists supported types in UI order: `bar`, `histogram`, `line`, `scatter`, `pie`, `treemap`, `boxplot`, `heatmap`, `cdf`, `scorecard`.
- `getChartTypeDefinition()` performs registry lookup.
- `isValidChartType()` validates arbitrary strings against the registry.

Dependencies:
- Only the `ChartType` union from `visualisation_node`.

Integration role:
- Central capability table likely consumed by chart config UI and data-loading/rendering logic referenced in comments.

Risks:
- Registry correctness depends on sync with the `ChartType` union and implementation files; comments note manual multi-file coordination.
- Capability flags are descriptive only; misuse elsewhere could create impossible UI combinations if not consistently honored.

Study notes:
- This file is intentionally extensibility-oriented: adding a chart type is a registry-driven workflow.

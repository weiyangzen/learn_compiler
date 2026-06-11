# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/metrics_enum_utils.ts

Source group: `group-007595-7987addd0a90`
Grouped report: `Docs/researches/groups/group-007595-7987addd0a90_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/metrics_enum_utils.ts`
- Purpose: helpers for turning protobuf enum definitions in `TraceMetricV2Spec` into UI-selectable `{value,label}` options.
- Important symbols/config: `enumKeyToLabel()`, generic `getEnumOptions(...)`, and specific wrappers `getMetricUnitOptions()`, `getPolarityOptions()`, `getDimensionUniquenessOptions()`.
- Dependencies: generated `protos`.
- Integration role: centralizes enum-to-label conversion for metrics UI, filtering out reverse numeric mappings, `UNSPECIFIED`, and `LEGACY` values. `getMetricUnitOptions()` appends synthetic `CUSTOM`.
- Risks/study notes: filtering is substring-based (`includes`), so future enum keys containing excluded patterns unintentionally would also disappear. Returned `value` is the enum key string, not numeric value, matching how `MetricsNode` later indexes back into the proto enum object.

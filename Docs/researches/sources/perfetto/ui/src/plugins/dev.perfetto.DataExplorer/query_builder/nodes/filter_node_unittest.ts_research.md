# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/filter_node_unittest.ts

Source group: `group-007595-7987addd0a90`
Grouped report: `Docs/researches/groups/group-007595-7987addd0a90_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/filter_node_unittest.ts`
- Purpose: regression tests for filter invalidation when upstream `ModifyColumnsNode` renames or removes columns.
- Important symbols/config: uses `createMockSourceNode`, `createColumnInfo`, `connectNodes`; constructs `ModifyColumnsNode` with aliased or unchecked columns and verifies `FilterNode.sourceCols` no longer expose old names.
- Dependencies: `FilterNode`, `ModifyColumnsNode`, `UIFilter`, test utilities.
- Integration role: covers the contract that filter validity is based on downstream-visible `finalCols`, not original source schema.
- Risks/study notes: assertions on `nodeDetails()` only check `content` existence, not exact rendered message, so UI regressions could slip through. Comments mention a prior failure mode where structural validation ignored column existence; these tests document the intended fix.

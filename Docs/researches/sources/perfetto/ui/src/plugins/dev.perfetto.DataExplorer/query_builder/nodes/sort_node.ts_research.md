# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sort_node.ts

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sort_node.ts`
- Purpose: node that orders rows by one or more upstream columns while preserving schema.
- Important symbols: `SortCriterion {colName, direction}`, `sortCols` resolves valid configured columns against current `sourceCols`, `nodeSpecificModify` combines a multiselect picker with draggable criteria ordering and direction toggles, `validate` requires an input plus at least one resolvable sort column, `getStructuredQuery` emits `withOrderBy` or passthrough.
- Dependencies: Mithril, `StructuredQueryBuilder`, node-issue helpers, `LabeledControl`/`OutlinedMultiSelect`/`DraggableItem`, `Button`, and node-doc/detail widgets.
- Integration role: pure relational operation layer; downstream schema is unchanged, but query semantics and result ordering are altered.
- Risks: stale `sortCriteria` entries remain in attrs if upstream columns disappear, though `sortCols` and validation ignore them; no deduplication beyond multiselect behavior is enforced at data level.
- Study notes: unlike some nodes, this one tolerates empty criteria at query-build time by returning a passthrough reference, preserving graph continuity even when the UI is not yet configured.

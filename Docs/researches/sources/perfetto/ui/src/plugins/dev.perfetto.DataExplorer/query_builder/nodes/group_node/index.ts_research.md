# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/group_node/index.ts

Source group: `group-007595-7987addd0a90`
Grouped report: `Docs/researches/groups/group-007595-7987addd0a90_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/group_node/index.ts`
- Purpose: `GroupNode` encapsulates an inner subgraph as one query node with external input ports and a single output represented by `endNode`.
- Important symbols/config: `GroupNodeAttrs.name`; `ExternalGroupConnection` records outside-source to inner-target mapping; constructor builds `secondaryInputs.connections` keyed by `groupPort`; `onPrevNodesUpdated()` synchronizes group port rewires back into inner nodes.
- Dependencies: Mithril, `QueryNode`/`SecondaryInputSpec`, `StructuredQueryBuilder`, `TextInput`, `InnerGraphPreview`, `perfettoSqlTypeToString`.
- Integration role: exposes inner graph output schema through `finalCols`, UI editing for name/preview/output columns, validation that all external ports are wired, and `getStructuredQuery()` as a passthrough query whose `innerQueryId` is the inner `endNode`.
- Risks/study notes: `clone()` reuses `this.context`, so cloned groups share callbacks/context state. Validation intentionally checks `secondaryInputs.connections` instead of trusting inner node pointers, because stale inner references can remain after disconnects. `getStructuredQuery()` does not rebuild inner SQL; it depends on inner nodes already being correctly wired.

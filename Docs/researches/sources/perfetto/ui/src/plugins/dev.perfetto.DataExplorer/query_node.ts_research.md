# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_node.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_node.ts`
- Purpose: core type/model definition for Data Explorer graph nodes and graph queries.
- Important symbols:
  `nextNodeId()`, `ensureCounterAbove()`, `NodeType`, `singleNodeOperation()`, `NodeActions`, `NodeContext`, `SecondaryInputSpec`, `QueryNode`, `Query`.
- Dependencies: only type imports plus `protos.PerfettoSqlStructuredQuery`; this file is intentionally low-level and serialization-oriented.
- Integration role: defines the contract all Data Explorer nodes must implement, including runtime-only context injection and serializable `attrs`.
- Risks:
  `nodeCounter` is module-global state; ID generation order depends on process lifetime and reset behavior in tests.
  `ensureCounterAbove` only understands decimal numeric IDs; non-numeric/custom IDs are ignored.
  `singleNodeOperation` must stay manually synchronized with `NodeType`; missing enum additions would cause behavior drift.
- Study notes: `NodeContext` is explicitly non-serialized, while `attrs` must be JSON-safe; `secondaryInputs.connections` is a `Map<number, QueryNode>` with cardinality metadata rather than a sparse array.

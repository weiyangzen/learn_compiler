# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/join_node.ts

Source group: `group-007595-7987addd0a90`
Grouped report: `Docs/researches/groups/group-007595-7987addd0a90_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/join_node.ts`
- Purpose: `JoinNode` joins exactly two sources with either equality-based or freeform SQL join conditions and explicit column selection from both sides.
- Important symbols/config: `JoinNodeAttrs` stores aliases, join mode/type, condition fields, and persisted `leftColumns`/`rightColumns`; `updateColumnArrays()` rebuilds column descriptors from connected nodes while preserving checked state, aliases, and `typeUserModified`.
- Dependencies: Mithril, `getSecondaryInput`, generated `protos`, `StructuredQueryBuilder.withJoin`, `JoinConditionSelector`, `JoinConditionDisplay`, `ResizableSqlEditor`, `Switch`, `NodeIssues`.
- Integration role: validation enforces exactly two sources, required aliases, condition completeness, upstream validity, and at least one selected output column. `getStructuredQuery()` maps UI state into either equality or freeform `JoinCondition` and populates `selectColumns` from checked output columns, including aliases.
- Risks/study notes: constructor defaults `autoExecute` to false and mode switch only enables it for equality mode. Column selection defaults to unchecked on first initialization, so a newly connected join is invalid until the user selects outputs. Freeform SQL is only checked for non-empty text, not syntax or alias correctness.

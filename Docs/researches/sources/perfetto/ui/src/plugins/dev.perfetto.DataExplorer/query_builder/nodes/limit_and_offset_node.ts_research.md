# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/limit_and_offset_node.ts

Source group: `group-007595-7987addd0a90`
Grouped report: `Docs/researches/groups/group-007595-7987addd0a90_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/limit_and_offset_node.ts`
- Purpose: `LimitAndOffsetNode` applies row limiting and skipping while otherwise passing upstream columns through unchanged.
- Important symbols/config: `LimitAndOffsetNodeAttrs.limit/offset` with defaults `10` and `0`; `nodeDetails()` summarizes active limit/offset; `nodeSpecificModify()` uses `InlineField` number inputs with non-negative integer validation.
- Dependencies: Mithril, `StructuredQueryBuilder.withLimitOffset`/`passthrough`, `setValidationError`, `createErrorSections`, `loadNodeDoc`.
- Integration role: validates only that a primary input exists and is valid. `getStructuredQuery()` becomes a passthrough when neither meaningful limit nor offset is set, preserving node identity in the query chain.
- Risks/study notes: UI input handlers keep the previous value on invalid parse rather than clearing or erroring immediately. Validation does not re-check numeric bounds from attrs, so malformed serialized state could rely on UI-side normalization or builder behavior.

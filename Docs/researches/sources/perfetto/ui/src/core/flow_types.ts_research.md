# Research: sources/perfetto/ui/src/core/flow_types.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/flow_types.ts`
- Purpose: shared types and helpers for flow visualization.
- Important symbols: `Flow`, `FlowPoint`, `FlowDirection`, `ALL_CATEGORIES`, and `getFlowCategories()`.
- Dependencies/integration: consumed by `FlowManager` and likely rendering layers elsewhere.
- Risks/study notes: `getFlowCategories()` uses flow-level category if present, otherwise unions begin/end slice categories, preserving split-by-comma semantics.

# Research: sources/perfetto/ui/src/assets/data_explorer/examples/joins_learning.json

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/assets/data_explorer/examples/joins_learning.json`
- Purpose: tutorial/example graph showing two join patterns: guided “Add column” enrichment and an explicit `join` node with aggregation/sort/limit pre-processing.
- Important symbols/config: Example 1 enriches `simple_slices` with `thread.is_main_thread` via `add_columns`; Example 2 filters `thread_state` to `Running`, aggregates `SUM(dur)` by `utid`, sorts descending, limits to 10, then inner-joins with slices on `utid`.
- Dependencies/integration: relies on node types `table`, `filter`, `aggregation`, `sort`, `limit_and_offset`, `join`, and `add_columns`; includes `labels` for in-UI instructional text and `selectedNodeId` for initial focus.
- Risks/study notes: the JSON stores rich column metadata inline (`type`, aliases, checked flags), so UI/schema drift can invalidate examples; `rootNodeIds` includes both source and derived nodes, which suggests the renderer may allow multiple visible roots rather than only true sources.

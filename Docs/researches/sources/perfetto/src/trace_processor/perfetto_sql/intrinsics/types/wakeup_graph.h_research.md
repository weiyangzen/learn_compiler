# Research: sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/wakeup_graph.h

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/wakeup_graph.h`
- Purpose: typed container for wakeup/critical-path graph traversal.
- Important symbols: `WakeupNode` fields mirror `_wakeup_graph` table columns; `WakeupGraph::kName = "WAKEUP_GRAPH"` stores `nodes_by_id` as `vector<optional<WakeupNode>>`.
- Dependencies: STL optional/vector.
- Integration role: consumed by `__intrinsic_critical_path_walk` per comment; direct-id indexing optimizes lookup.
- Risks/study notes: design assumes wakeup-graph ids are dense enough for vector indexing; sparse ids would waste memory.

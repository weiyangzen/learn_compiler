# Research: sources/mold/third-party/tbb/include/oneapi/tbb/info.h

Source group: `group-007403-78fc811e4af0`
Grouped report: `Docs/researches/groups/group-007403-78fc811e4af0_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/info.h`

Purpose: public topology/introspection utilities for NUMA/core-type aware scheduling, compiled only when arena binding support is enabled.

Important symbols/configuration:
- Entire header is gated by `__TBB_ARENA_BINDING`.
- Public IDs: `numa_node_id`, `core_type_id`.
- `constraints` struct stores optional scheduling hints: `numa_id`, `max_concurrency`, `core_type`, `max_threads_per_core`, with fluent setters.
- Runtime-exported queries in `r1`: `numa_node_count`, `fill_numa_indices`, `numa_default_concurrency`, `core_type_count`, `fill_core_type_indices`, `constraints_default_concurrency`, `constraints_threads_per_core`.
- Convenience wrappers: `numa_nodes()`, `core_types()`, `default_concurrency(numa_node_id)`, `default_concurrency(constraints)`.

Dependencies/integration:
- Uses `std::vector` to materialize runtime topology info.
- Designed to feed scheduler/task_arena constraints, though the actual consumers are outside this snippet.

Risks:
- API availability depends entirely on `__TBB_ARENA_BINDING`; code using it must tolerate absence.
- `constraints` fields default to `-1` sentinel values; there is no validation in setters.
- Reserved parameters in `r1` calls indicate ABI growth points.

Study notes:
- This is a thin inline veneer over runtime topology discovery.
- `default_concurrency(constraints)` short-circuits to `c.max_concurrency` when positive, avoiding runtime lookup.

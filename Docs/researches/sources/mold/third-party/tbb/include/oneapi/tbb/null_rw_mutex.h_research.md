# Research: sources/mold/third-party/tbb/include/oneapi/tbb/null_rw_mutex.h

Source group: `group-007403-78fc811e4af0`
Grouped report: `Docs/researches/groups/group-007403-78fc811e4af0_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/null_rw_mutex.h`

Purpose: no-op read/write mutex type for generic code paths that want an RW-mutex interface without synchronization cost.

Important symbols/configuration:
- `null_rw_mutex` with nested `scoped_lock`.
- Supports writer/reader-style methods: `lock`, `lock_shared`, `try_lock_shared`, `upgrade_to_writer`, `downgrade_to_reader`, all succeeding trivially.
- Traits: `is_rw_mutex = true`, `is_recursive_mutex = true`, `is_fair_mutex = true`.

Dependencies/integration:
- Used as a policy type in templates such as flow-graph caches/buffers when locking can be omitted.

Risks:
- Same as `null_mutex`: zero protection. Shared/exclusive distinctions are semantic no-ops.
- `scoped_lock::is_writer()` always returns true, so code must not depend on a meaningful mode query under this type.

Study notes:
- Important for understanding why some containers in `flow_graph.h` can be instantiated with either `spin_rw_mutex` or `null_rw_mutex`.

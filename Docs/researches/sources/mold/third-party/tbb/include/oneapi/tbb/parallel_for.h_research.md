# Research: sources/mold/third-party/tbb/include/oneapi/tbb/parallel_for.h

Source group: `group-007403-78fc811e4af0`
Grouped report: `Docs/researches/groups/group-007403-78fc811e4af0_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/parallel_for.h`

Purpose: public parallel loop algorithm for range-based and index-based iteration, with partitioner and task-group-context support.

Important symbols/configuration:
- C++20 concepts: `parallel_for_body`, `parallel_for_index`, `parallel_for_function`.
- Core task type: `start_for<Range, Body, Partitioner>`, a `task` that owns range, body, partition state, parent node, and small-object allocator.
- Public overloads support:
  - generic `Range` + `Body`
  - integer-style `first, last[, step], function`
  - partitioners: default, `simple_partitioner`, `auto_partitioner`, `static_partitioner`, `affinity_partitioner`
  - optional `task_group_context&`
- `parallel_for_body_wrapper` converts stepped integer loops into a `blocked_range<Index>` body.

Dependencies/integration:
- Relies on `partitioner.h`, `blocked_range.h`, `task_group.h`, `_task.h`, `_small_object_pool.h`.
- Scheduling and wait behavior go through low-level task APIs such as `execute_and_wait`, `spawn_task`, `fold_tree`, `wait_node`, `tree_node`.

Risks:
- Integer overloads reject `step <= 0` via `throw_exception(exception_id::nonpositive_step)`.
- Correctness/performance depend on `Range` and `Partitioner` satisfying implicit contracts from internal partitioner code.
- `parallel_for_index` concept requires arithmetic properties that custom index types must satisfy precisely.

Study notes:
- The algorithm is task-tree based: splitting allocates right siblings and continuation parents explicitly.
- `start_for::run` creates a fresh `task_group_context(PARALLEL_FOR)` unless the caller supplies one.
- Range-based and integer-based overloads converge through the same task engine.

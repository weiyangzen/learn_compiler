# Research: sources/mold/third-party/tbb/include/oneapi/tbb/parallel_reduce.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/parallel_reduce.h`
Implements `parallel_reduce` and `parallel_deterministic_reduce` over TBB tasks. Core machinery is `start_reduce`, `start_deterministic_reduce`, and per-join tree nodes (`reduction_tree_node`, `deterministic_reduction_tree_node`), with `lambda_reduce_body` adapting lambda-based APIs to the body concept. It depends on `detail/_task.h`, `partitioner.h`, `task_group.h`, `profiling.h`, allocator helpers, and `fold_tree`/`tree_node` from `partitioner.h`. Integration role: header-only front-end for parallel reductions, selecting partitioner behavior and cancellation context; deterministic mode gives stable join order by materializing the right body eagerly. Risks/study notes: body split/join must be thread-safe; right-child “zombie” body construction uses placement new plus parent refcount/acquire ordering, so lifetime/memory-order correctness is central; cancellation suppresses joins.

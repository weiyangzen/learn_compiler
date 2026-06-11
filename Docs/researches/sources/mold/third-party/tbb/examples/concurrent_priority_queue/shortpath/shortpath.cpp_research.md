# Research: sources/mold/third-party/tbb/examples/concurrent_priority_queue/shortpath/shortpath.cpp

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/examples/concurrent_priority_queue/shortpath/shortpath.cpp`
Shortest-path demo using `concurrent_priority_queue`, `task_group`, per-vertex `spin_mutex` locks, and parallel graph construction. Core symbols are `open_set`, `shortpath_helper`, `g_distance`, `f_distance`, `predecessor`, and spawn throttling with `num_spawn`/`max_spawn`. Risk is subtle coordination: correctness depends on relaxed task spawning and careful stale-entry pruning via `f_distance`.

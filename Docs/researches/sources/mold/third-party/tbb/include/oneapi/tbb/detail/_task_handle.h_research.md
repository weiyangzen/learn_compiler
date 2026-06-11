# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_task_handle.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_task_handle.h`
- Purpose: move-only wrapper for transferring ownership of deferred task objects.
- Important symbols: `d2::task_handle_task`, `d2::task_handle`, `task_handle_accessor`, and the custom `unique_ptr` deleter.
- Dependencies/integration: built on `_task.h`, `_small_object_pool.h`, and `wait_tree_vertex_interface`. It is clearly designed to hand tasks across higher-level APIs while keeping runtime task ownership explicit.
- Implementation notes: `task_handle_task` reserves a wait-tree reference on construction and releases it in the destructor. `finalize()` routes destruction through `small_object_allocator`, optionally with `execution_data`.
- Risks/study notes: handle emptiness is explicit and comparable to `nullptr`. Accessor functions are the privileged bridge into internal code; misuse of `release()` would bypass automatic cleanup.

# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_task.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_task.h`
- Purpose: core task-runtime interface definitions for spawn/wait/suspend plumbing, wait-context trees, execution metadata, and the base `task` ABI.
- Important symbols: `slot_id`, `wait_context`, `wait_tree_vertex_interface`, `wait_context_vertex`, `reference_vertex`, `execution_data`, `spawn`, `execute_and_wait`, `wait`, `task_traits`, and `task`.
- Dependencies/integration: binds public-facing task abstractions to exported runtime entry points in `r1`; also depends on profiling hooks and `_small_object_pool.h`.
- ABI/implementation notes: `task` is `alignas(64)` with a fixed-size reserved payload and a `static_assert(sizeof(task) == task_alignment)`, so layout stability matters. `wait_context` uses a 64-bit refcount with high bits reserved for overflow detection/traits.
- Configuration: resumable-task helpers appear only under `__TBB_RESUMABLE_TASKS`, but stub runtime declarations are always present.
- Risks: this is central ABI surface. The visible header mixes ownership, waiting, cancellation contracts, and runtime callbacks. Any layout or semantic drift here would have broad impact across the vendored TBB runtime.

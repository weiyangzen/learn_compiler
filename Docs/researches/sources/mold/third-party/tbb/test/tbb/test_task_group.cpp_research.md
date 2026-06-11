# Research: sources/mold/third-party/tbb/test/tbb/test_task_group.cpp

Source group: `group-007422-53c47d236e5c`
Grouped report: `Docs/researches/groups/group-007422-53c47d236e5c_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_task_group.cpp`
- Purpose: validates `tbb::task_group` and optional `isolated_task_group` for thread safety, parallel spawn/wait, cancellation, exception handling, missing-wait diagnostics, move semantics, stack-overflow avoidance, async waiters, task-handle preview behavior, and context isolation.
- Important symbols/config: `SharedGroupBodyImpl`/`SharedGroupBody` for concurrent ownership/wait patterns; Fibonacci task classes for recursive scheduling; `ThrowingTask` plus `LaunchChildrenWithFunctor` for cancellation/exception semantics; `SelfRunner` for self-submission; `accept_task_group_context` namespace for external `task_group_context` behavior. Gated by `TBB_USE_EXCEPTIONS`, `TBB_PREVIEW_ISOLATED_TASK_GROUP`, `__TBB_PREVIEW_TASK_GROUP_EXTENSIONS`, `EMSCRIPTEN`, ASAN.
- Dependencies: `task_group`, `global_control`, `task_arena`, `parallel_for`, concurrency tracker, memory-usage helper, spin barriers, and native thread-parallel helper from the test harness.
- Integration role: exercises the semantics that higher-level parallel algorithms rely on: `run`, `wait`, `run_and_wait`, cancellation propagation, bounded nesting, and interaction with arenas and isolated contexts.
- Risks: several tests are stressy and timing-dependent; memory-leak stabilization loops assume allocator behavior settles; missing-wait tests validate exception-based diagnostics and will be brittle if implementation policy changes; preview-only sections track unstable API surface.
- Study notes: `RunCancellationAndExceptionHandlingTests` is the semantic core; `TestThreadSafety` probes lifecycle/ownership safety under reuse; the stack-overflow tests are specifically about deep stealing and scheduler depth limiting, not Fibonacci correctness.

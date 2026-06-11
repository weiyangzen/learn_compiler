# Research: sources/mold/third-party/tbb/test/tbb/test_task.cpp

Source group: `group-007421-43c059b4f124`
Grouped report: `Docs/researches/groups/group-007421-43c059b4f124_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_task.cpp`
- Purpose: extensive internal scheduler/task API tests spanning low-level `tbb::detail::d1::task`, `spawn`, `execute_and_wait`, cancellation, resumable tasks, arena submission, priority inversion, observers, and cleanup edge cases.
- Important symbols:
  - `CountingTask<Body>`: reusable task subclass tracking static execute/cancel counts and releasing a `wait_context`.
  - `test_cancellation_on_exception`: repeatedly runs a throwing task through `execute_and_wait`, optionally resetting the `task_group_context` between iterations.
  - Several parallelism tests combine `spawn`, `execute_and_wait`, barriers, and external `parallel_for` threads to validate scheduler throughput and correctness.
  - `SpawningTaskBody`: tasks that actively spawn more tasks from a shared pool.
  - Resumable-task section (`#if __TBB_RESUMABLE_TASKS`) introduces:
    - `suspended_task`
    - `bypass_task`
    - isolation/resume interaction tests
    - critical-task plus resume stress
    - all-workers-sleep scenario
  - `resubmitting_task`: repeatedly resubmits itself into an arena to stress scheduling.
- Dependencies/configuration:
  - Uses many internal TBB detail APIs: `tbb::detail::d1::task`, `wait_context`, `spawn`, `wait`, `execute_and_wait`, `submit`.
  - Also depends on public `task_group`, `parallel_for`, `task_arena`, `global_control`, observers, `concurrent_vector`.
  - Many tests are gated by `TBB_USE_EXCEPTIONS` or `__TBB_RESUMABLE_TASKS`.
- Integration role: this is a deep scheduler/runtime regression file, covering internal ABI-sensitive behavior beyond normal public API usage.
- Risks:
  - High reliance on `tbb::detail::*` internals makes the test coupled to implementation details and internal ABI evolution.
  - Several tests are intentionally stressy and timing-sensitive: priority inversion, enqueue with exception, arena destruction with pending enqueue, leaked proxy observers, thread-limit forcing.
  - Static counters in `CountingTask` require explicit `reset()` and can cross-contaminate if a test aborts early.
- Study notes:
  - `execute()` and `cancel()` both release the wait context; this is critical for the cancellation tests not to deadlock.
  - The resumable-task tests repeatedly assert that suspend callbacks run on the suspending thread before the task yields.
  - `TEST_CASE("Force thread limit on per-thread reference_vertex")` is really about `task_group` reference management under many per-thread groups, despite the odd test title.

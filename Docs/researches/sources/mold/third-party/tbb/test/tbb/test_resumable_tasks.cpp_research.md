# Research: sources/mold/third-party/tbb/test/tbb/test_resumable_tasks.cpp

Source group: `group-007421-43c059b4f124`
Grouped report: `Docs/researches/groups/group-007421-43c059b4f124_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_resumable_tasks.cpp`
- Purpose: stress and correctness tests for `tbb::task::suspend`/`resume` and resumable-task interaction with arenas, nested parallelism, observers, external threads, and ETS state.
- Important symbols:
  - `AsyncActivity` / `EpochAsyncActivity`: external thread pools that receive `tbb::task::suspend_point`s and later call `tbb::task::resume`; epoch variant increments a shared epoch on resume.
  - `SuspendBody` / `EpochSuspendBody`: bodies passed to `tbb::task::suspend`, verifying same-thread callback execution and capturing epochs.
  - `TestSuspendResume`: high-volume nested `parallel_for` suspend/resume test; checks `ets_suspend_aware` thread-local preservation and epoch advancement.
  - `OutermostArenaBody` / `InnermostArenaBody`: nested arena recall tests, including same-arena vs different-arena paths.
  - `TestCleanupMaster`, `TestNativeThread`, `TestObservers`: external-thread, cleanup, and observer-entry/exit coverage.
  - `TestCaseGuard`: per-test guard that raises thread/stack limits and verifies no nested reentry of the test harness state.
- Dependencies/configuration:
  - Entire file is gated by `#if __TBB_RESUMABLE_TASKS`.
  - Uses `tbb/task.h`, `task_arena`, `parallel_for`, `task_group`, `task_scheduler_observer`, `global_control`, and `enumerable_thread_specific` with `tbb::ets_suspend_aware`.
  - Some tests are disabled on `EMSCRIPTEN`.
- Integration role: exercises advanced scheduler internals around coroutine-like suspension, worker recall, and external resumption.
- Risks:
  - Heavy stress patterns and explicit thread pools can expose timing-sensitive flakiness.
  - `CHECK(m_tagQueue.empty())` in async activity destructors assumes all queued suspend points were eventually resumed before shutdown.
  - The nested arena correctness check is intentionally partial: comments note it is only guaranteed for “not-same” nested arena entry.
- Study notes:
  - The file is mostly scheduler-internal validation, not user-facing API examples.
  - `ObserverTracker` verifies entry/exit balance using `thread_local` state; it is a useful model for arena-observer invariants.
  - `iter_size` is reduced under sanitizers to keep runtime practical.

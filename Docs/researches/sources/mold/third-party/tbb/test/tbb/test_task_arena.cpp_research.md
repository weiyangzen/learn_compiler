# Research: sources/mold/third-party/tbb/test/tbb/test_task_arena.cpp

Source group: `group-007422-53c47d236e5c`
Grouped report: `Docs/researches/groups/group-007422-53c47d236e5c_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_task_arena.cpp`
- Purpose: large conformance/regression/stress suite for `tbb::task_arena`, `this_task_arena`, observers, isolation, attach semantics, concurrency limits, worker migration, enqueue behavior, move/return-value semantics, and exception propagation.
- Important symbols/config: `ArenaObserver`, `IndexTrackingBody`, `AsynchronousWork`, `TestArenaConcurrencyBody`, `TaskArenaValidator`, `simple_observer`, `arena_handler`; heavy use of `tbb::detail::d1::wait_context`, `wait`, `execute_and_wait`, and `task` shows this test reaches into scheduler internals, not just public API. Compile-time gating via `TBB_USE_EXCEPTIONS`, `EMSCRIPTEN`, `__TBB_PREVIEW_TASK_GROUP_EXTENSIONS`, `__TBB_TCM_TESTING_ENABLED`, `TBB_TEST_LOW_WORKLOAD`.
- Dependencies: TBB headers for arenas, observers, task groups, `parallel_for`, `global_control`, ETS, concurrent containers, spin mutexes/RW mutexes; harness utilities such as `SpinBarrier`, `ConcurrencyTracker`, FP control, CPU time, dummy work, thread-count helpers.
- Integration role: validates subtle scheduler contracts that `mold` inherits through bundled oneTBB, especially slot assignment, worker/external-thread separation, arena attach behavior, isolation boundaries, worker oversubscription, and safe observer/arbitrary functor lifetimes.
- Risks: many tests depend on timing and probabilistic stress (`Sleep`, busy waits, repeated loops, warnings instead of hard failures in some paths); uses non-public `tbb::detail::d1` APIs and debug helpers like `debug_wait_until_empty`, so it is sensitive to internal ABI changes; some tests are intentionally skipped/softened on specific platforms.
- Study notes: useful entry points are `TestConcurrentFunctionality`, `TestAttach`, `TestIsolatedExecute`, `StressTestMixFunctionality`, and `TestDefaultWorkersLimit`; the file doubles as a catalog of scheduler edge cases and historical bug regressions.

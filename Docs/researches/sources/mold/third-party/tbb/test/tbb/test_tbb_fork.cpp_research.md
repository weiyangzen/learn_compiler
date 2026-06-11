# Research: sources/mold/third-party/tbb/test/tbb/test_tbb_fork.cpp

Source group: `group-007422-53c47d236e5c`
Grouped report: `Docs/researches/groups/group-007422-53c47d236e5c_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_tbb_fork.cpp`
- Purpose: standalone process-level regression test for scheduler attach/finalize behavior around fork/native-thread nesting and blocking vs non-blocking termination.
- Important symbols/config: `RunWorkersBody`, `RunInNativeThread`, `TestBlockNonblock`, `TestTasksInThread`, `TestNestingTSI`, `TestAutoInit`; uses `tbb::task_scheduler_handle{tbb::attach{}}` and `tbb::finalize(..., std::nothrow)` rather than doctest cases.
- Dependencies: `global_control`, `parallel_for`, `blocked_range`, cache-aligned allocation, harness `NativeParallelFor` and assertions. Platform split is significant: Windows tracks worker thread handles via `concurrent_hash_map`; POSIX uses `fork`, `sigaction`, `sigwait`, `waitpid`, `alarm`.
- Integration role: verifies safe lifecycle of TBB scheduler state when embedding TBB into applications that attach/detach repeatedly, spawn native threads, or fork after scheduler activity.
- Risks: this is highly OS/runtime sensitive; correctness depends on signal handling and child-process timeout logic on POSIX, and on thread-handle termination checks on Windows. It also covers deprecated-ish attach/finalize patterns more than modern high-level usage.
- Study notes: `main()` is the orchestration; `CallParallelFor()` is the warm-up/work trigger that causes worker creation and allocator activity before each lifecycle transition.

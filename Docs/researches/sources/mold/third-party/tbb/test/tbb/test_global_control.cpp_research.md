# Research: sources/mold/third-party/tbb/test/tbb/test_global_control.cpp

Source group: `group-007419-27caecac09bb`
Grouped report: `Docs/researches/groups/group-007419-27caecac09bb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_global_control.cpp`
- Purpose: tests scheduler lifetime control via `tbb::task_scheduler_handle`, `tbb::finalize`, auto-init interactions, blocking termination, and exception behavior.
- Important symbols/configuration: RAII helper `task_scheduler_handle_guard`; namespace `TestBlockingTerminateNS`; `TestMultpleWaitBody`, `TestExceptions`, `TestTerminationAndAutoinit`; regression tests for reference decrease and concurrent handle destruction.
- Dependencies: `tbb/global_control.h`, `parallel_for`, `task_group`, `task_arena`, plus concurrency helpers in `common/utils_concurrency_limit.h` and barriers in `common/spin_barrier.h`.
- Integration role: protects low-level scheduler attach/finalize semantics that affect embedding, external-thread usage, and teardown safety.
- Risks: highly timing-sensitive and thread-count-sensitive; exception coverage is conditional on `TBB_USE_EXCEPTIONS`; one path is disabled on Emscripten and another notes a single-threaded arena leak issue.
- Study notes: the central behavioral distinction is whether the scheduler was auto-initialized or explicitly attached; `finalize(..., std::nothrow)` returning `true/false` is treated as an observable contract.

# Research: sources/mold/third-party/tbb/test/tbb/test_eh_algorithms.cpp

Source group: `group-007418-ce7012d2ae30`
Grouped report: `Docs/researches/groups/group-007418-ce7012d2ae30_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_eh_algorithms.cpp`
- **Purpose:** Stress-tests TBB algorithm exception and cancellation behavior for `parallel_for`, `parallel_reduce`, `parallel_for_each`, and `parallel_pipeline`, including nested execution, isolated `task_group_context`s, feeder-added work, and external cancellation.
- **Important symbols/config:** Range constants (`FLAT_RANGE`, `OUTER_RANGE`, grains) shape deterministic task splitting. `context_specific_counter` tracks cancellation observations per `task_group_context*`. Shared globals from `common/exception_handling.h` and this file (`g_FedTasksCount`, `g_OuterParCalls`, `g_TGCCancelled`, `g_NumTokens`) drive assertions about throws, catches, and surviving tasks.
- **Core test structure:** `ResetGlobals()` reinitializes EH/cancellation state; `NumSubranges()` and `CountSubranges()` estimate expected body invocations; reusable bodies (`SimpleParForBody`, `OuterParForBody`, `SimpleParForEachBody`, `SimpleFilter`, etc.) inject `ThrowTestException(1)` or poll `tbb::is_current_task_group_canceling()`. `TRY/CATCH/...` macros encode expected propagation behavior.
- **Dependencies:** Pulls in TBB algorithm headers, `task_group_context`, `task_arena`, `global_control`, and common test helpers like `ConcurrencyTracker`, `RunCancellationTest`, `Cancellator`, `WaitUntilConcurrencyPeaks`, and iterator shims for `parallel_for_each`.
- **Integration role:** This is a broad regression harness for runtime semantics, not functional output. It validates cancellation propagation boundaries between parent/child algorithms, especially default-bound vs `isolated` contexts and externally cancelled task groups.
- **Risks:** Heavily timing-sensitive and partly white-box. Many assertions allow “in-flight” slack of up to `g_NumThreads`. Some coverage is platform-gated (`!EMSCRIPTEN`), affinity partitioner coverage is disabled, and pipeline tests have sanitizer-specific handling via `task_scheduler_handle`.
- **Study notes:** Read this together with `common/exception_handling.h`; most semantics come from globals/macros defined there. The most important distinction is whether inner work shares the parent context, runs in an isolated context, or catches exceptions locally.

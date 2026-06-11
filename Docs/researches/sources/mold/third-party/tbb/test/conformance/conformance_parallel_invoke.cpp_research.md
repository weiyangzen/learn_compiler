# Research: sources/mold/third-party/tbb/test/conformance/conformance_parallel_invoke.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_parallel_invoke.cpp`
Purpose: tests `parallel_invoke` correctness across varying arities, explicit `task_group_context`, exception propagation, and cancellation. Core structures are `correctness_test_case<TaskCount>`, `exception_handling_test_case<TaskCount>`, `ParInvokeLauncher`, and shared cancellation globals from `parallel_invoke_common.h`/`exception_handling.h`.
Dependencies/integration: uses `common/test.h`, concurrency-limit helpers, exception/cancellation harnesses, and `parallel_invoke_call<...>::perform` metaprogramming from common support. Risks/study notes: exception coverage grows exponentially with `TaskCount` because it iterates all bitmasks; cancellation testing is intentionally coupled to helper globals (`g_CurExecuted`, `Cancellator`), so understanding the common harness is necessary to interpret failures.

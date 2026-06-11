# Research: sources/mold/third-party/tbb/test/common/exception_handling.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/exception_handling.h`
Central exception/cancellation harness for TBB tests. It declares many global counters/flags (`g_ExceptionsThrown`, `g_ExceptionCaught`, `g_ExceptionInMaster`, `g_SolitaryException`, `g_PipelinesStarted`, etc.), `eh_test_observer` for tracking actual worker entry/exit, `ResetEhGlobals`, throwing helpers, `TRY`/`CATCH`/`ASSERT_EXCEPTION` macros, `WaitUntilConcurrencyPeaks`, and cancellation helpers (`Cancellator`, `RunCancellationTest`). It depends on TBB tasking APIs, `concurrency_tracker.h`, doctest macros, and compile-time switches like `TBB_USE_EXCEPTIONS`, `UTILS_EXCEPTION_HANDLING_SIMPLE_MODE`, `USE_TASK_SCHEDULER_OBSERVER`; the main study point is that behavior is heavily stateful and macro-driven, with many namespace-scope definitions that would be ODR-sensitive if included in multiple translation units.

# Research: sources/llvm-project/third-party/benchmark/src/thread_manager.h

## Purpose
This header defines the internal coordination object used by benchmark worker threads to synchronize start/stop phases, publish results, and signal completion.

## Important APIs/Data Structures
`ThreadManager` owns a benchmark result mutex, an atomic live-thread counter, a start/stop `Barrier`, a completion condition variable, and a guarded `Result` struct containing iterations, real/cpu/manual time, complexity N, labels, skip status, and counters.

## Control Flow
Threads call `StartStopBarrier()` to synchronize measured phases. Each thread calls `NotifyThreadComplete()` when done, which removes it from the barrier and notifies waiters when the live count reaches zero. The controlling thread calls `WaitForAllThreads()` to block until all workers finish.

## Dependencies
The header depends on atomics, `benchmark/benchmark.h`, and internal mutex/barrier primitives from `mutex.h`.

## Integration Points
Benchmark execution code uses `ThreadManager::results` as the shared aggregation point for per-thread timing, counters, labels, skip messages, and complexity data.

## Risks
Correctness depends on every participating thread calling completion exactly once. Result mutation must hold `GetBenchmarkMutex()`; bypassing the guard risks races across benchmark threads.

## Test/Build Signals
`internal_threading_test.cc`, `benchmark_setup_teardown_test.cc`, `fixture_test.cc`, and other multi-threaded benchmark tests exercise synchronization and result aggregation behavior.

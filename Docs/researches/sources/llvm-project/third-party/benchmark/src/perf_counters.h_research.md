# Research: sources/llvm-project/third-party/benchmark/src/perf_counters.h

## Purpose
This header declares Google Benchmark's internal performance-counter abstraction. It lets benchmark runs collect hardware or OS-specific PMU counters, snapshot them before and after a measured interval, and publish deltas as benchmark measurements.

## Important APIs/Data Structures
`PerfCounterValues` owns fixed inline storage for up to `kMaxCounters` counter values plus padding required by grouped counter reads. `PerfCounters` is a move-only RAII handle for opened counter descriptors and names. `PerfCountersMeasurement` wraps a `PerfCounters` instance with start/end `PerfCounterValues` and exposes `Start()`/`Stop()` for the runner.

## Control Flow
Callers create counters through `PerfCounters::Create()`, construct `PerfCounterValues` sized to the counter count, and call `Snapshot()` to delegate platform reads into `PerfCounterValues::Read()`. `PerfCountersMeasurement::Start()` snapshots the baseline, while `Stop()` snapshots again, subtracts start values from end values, and appends named measurements.

## Dependencies
The header depends on public benchmark declarations for `ClobberMemory`, internal checks/logging, mutex utilities, and platform headers such as `unistd.h` outside Windows. Implementations for creation, initialization, support checks, reading, and closing are provided in platform-specific benchmark sources.

## Integration Points
The benchmark runner uses `PerfCountersMeasurement` when the user requests `--benchmark_perf_counters`. Resulting pairs become user-counter-like measurements in reporter output and are validated by perf counter tests.

## Risks
The storage limit of 32 counters is enforced by `BM_CHECK_LE`; requesting more is fatal in assertion-enabled builds. Snapshot behavior is mostly disabled on Windows in this header. Counter validity depends on platform permissions, kernel support, and stable group-leader read semantics.

## Test/Build Signals
`perf_counters_gtest.cc` directly exercises initialization, invalid counters, snapshots, reopening, multithreaded reads, and hardware limits. `perf_counters_test.cc` checks reporter output when perf counters are enabled from CTest.

# Research: sources/llvm-project/third-party/benchmark/include/benchmark/benchmark.h

## Purpose
Defines the public C++ API for Google Benchmark: initialization, benchmark registration, benchmark execution state, user counters, complexity annotations, memory management hooks, fixtures, registration macros, `BENCHMARK_MAIN`, system context, and reporter interfaces.

## Important APIs/Data Structures
Key exported APIs include `Initialize`, `Shutdown`, `RunSpecifiedBenchmarks`, `RegisterBenchmark`, `ClearRegisteredBenchmarks`, `CreateDefaultDisplayReporter`, `GetBenchmarkFilter`, `SetBenchmarkFilter`, `GetBenchmarkVerbosity`, `SetDefaultTimeUnit`, `RegisterMemoryManager`, and `AddCustomContext`. Core types include `benchmark::State`, `Counter`, `UserCounters`, `MemoryManager`, `Fixture`, `CPUInfo`, `SystemInfo`, `BenchmarkReporter`, `ConsoleReporter`, `JSONReporter`, `CSVReporter`, and `internal::Benchmark`. Macros such as `BENCHMARK`, `BENCHMARK_CAPTURE`, `BENCHMARK_TEMPLATE`, fixture macros, `BENCHMARK_MAIN`, `DoNotOptimize`, and `ClobberMemory` form much of the user-facing API.

## Control Flow
Static registration macros allocate `internal::FunctionBenchmark` or fixture-derived benchmarks and register them with `RegisterBenchmarkInternal`. User code calls `Initialize`, optionally checks unrecognized arguments, then calls `RunSpecifiedBenchmarks`, which resolves instances and drives runner/reporting code. Inside a benchmark, `State::begin/end` or `KeepRunning` starts timing through `StartKeepRunning`, decrements iteration counters, and finishes through `FinishKeepRunning`.

## Dependencies
Depends on standard containers, atomics and type traits when C++11 is available, compiler/platform feature macros, and `benchmark/export.h`. It declares internal relationships to `BenchmarkInstance`, `ThreadTimer`, `ThreadManager`, and `PerfCountersMeasurement` implemented in `src`.

## Integration Points
This header is consumed by benchmark authors and by nearly every implementation file. Reporter subclasses receive `BenchmarkReporter::Run` records from `benchmark_runner.cc`; registration macros connect to `benchmark_register.cc`; `State` methods are implemented in `benchmark.cc`; names are formatted by `benchmark_name.cc`.

## Risks
The file is ABI-sensitive because exported classes and enum values cross library boundaries. `DoNotOptimize` uses compiler-specific inline assembly and has different behavior across GCC, Clang, MSVC, and fallback platforms. `State` has strict sequencing expectations: returning before the loop finishes, mixing `KeepRunning` with range-for usage, or calling timing methods after skip can trigger checks. Macro registration relies on static initialization order and unique-name generation.

## Test/Build Signals
Build signals include compiling C++03/C++11/C++17 consumers, shared and static builds, and platform-specific compiler paths. Runtime signals include successful benchmark registration, correct `BENCHMARK_MAIN` behavior, reporter output for counters/complexity/memory, and tests that detect misuse of iteration/timing state.

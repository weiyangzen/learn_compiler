# Research: sources/llvm-project/third-party/benchmark/src/benchmark_api_internal.cc

## Purpose
Implements `BenchmarkInstance`, the internal immutable view of one concrete benchmark configuration after a registered family has been expanded into specific arguments and thread count.

## Important APIs/Data Structures
Implements `BenchmarkInstance::BenchmarkInstance`, `Run`, `Setup`, and `Teardown`. It fills `BenchmarkName` fields, timing choices, complexity settings, statistics references, repetitions, min times, iteration counts, thread count, and callbacks.

## Control Flow
The constructor copies configuration from `internal::Benchmark`, builds the display/run name from function name, args, arg names, min times, iterations, repetitions, time type, and threads. `Run` constructs a real `State` with timer/manager/perf-counter pointers and invokes the benchmark. `Setup` and `Teardown` construct minimal one-iteration state objects and call registered callbacks if present.

## Dependencies
Depends on `benchmark_api_internal.h`, public `benchmark.h`, and `string_util.h` for `StrFormat`.

## Integration Points
Instances are created by `BenchmarkFamilies::FindBenchmarks` in `benchmark_register.cc`, consumed by `BenchmarkRunner`, and displayed by reporters through `BenchmarkName`.

## Risks
`args_` is stored as a reference into the owning benchmark family's argument vectors; instances must not outlive registered families. Setup/teardown callbacks receive a `State` with null timer/manager/perf-counter pointers, so callbacks must not call timing or skip/reporting methods. Naming logic must remain compatible with filters and reporter expectations.

## Test/Build Signals
Signals include correct names for argument labels, thread suffixes, min-time/warmup/iteration/repetition suffixes, setup/teardown invocation once per run, and valid execution through `BenchmarkRunner`.

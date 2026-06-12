# Research: sources/llvm-project/third-party/benchmark/test/benchmark_min_time_flag_iters_test.cc

## Purpose
This test verifies the `--benchmark_min_time=<N>x` syntax, where the suffix requests an explicit iteration count instead of a duration.

## Important APIs/Data Structures
It defines a `TestReporter` subclass of `ConsoleReporter` that records `Run::iterations` and a simple `BM_MyBench` benchmark.

## Control Flow
`main()` appends `--benchmark_min_time=4x` to a fake argv, initializes benchmark state, runs only `BM_MyBench`, then asserts the returned benchmark count is one and the reported iteration count is exactly four.

## Dependencies
The test depends on assertions, argv manipulation, `benchmark/benchmark.h`, and reporter APIs.

## Integration Points
It exercises command-line parsing, benchmark runner iteration selection, and reporter delivery of run metadata.

## Risks
This test mutates argv manually; incorrect fake argc reuse would mask parser issues. It assumes no external command-line flag overrides the appended value.

## Test/Build Signals
Registered as `min_time_flag_iters` in CMake and run without extra flags beyond the executable invocation.

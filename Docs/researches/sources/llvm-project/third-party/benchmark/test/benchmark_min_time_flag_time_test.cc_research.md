# Research: sources/llvm-project/third-party/benchmark/test/benchmark_min_time_flag_time_test.cc

## Purpose
This test validates duration parsing for `--benchmark_min_time`, both bare numeric seconds and explicit `s` suffix values.

## Important APIs/Data Structures
`TestReporter` overrides `ReportRunsConfig` to record min-time values. `DoTestHelper` runs benchmark initialization and execution against a supplied argv.

## Control Flow
`main()` appends first `--benchmark_min_time=4`, then `--benchmark_min_time=4.0s`, and each call asserts the reporter receives `4.0` seconds for `BM_MyBench`.

## Dependencies
It uses assertions, `<cmath>`, `<limits>`, manual argv handling, and `benchmark/benchmark.h`.

## Integration Points
The test touches command-line parsing, runner configuration reporting, and reporter callback contracts.

## Risks
Repeated calls to `benchmark::Initialize` in one process depend on benchmark library flag-reset behavior. Floating comparison uses machine epsilon because the expected value is exactly representable.

## Test/Build Signals
Registered as `min_time_flag_time` by the CMake test harness.

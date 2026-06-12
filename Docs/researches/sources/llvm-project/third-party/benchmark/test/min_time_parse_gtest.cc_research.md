# Research: sources/llvm-project/third-party/benchmark/test/min_time_parse_gtest.cc

## Purpose
This gtest validates debug-mode diagnostics for malformed `--benchmark_min_time` values.

## Important APIs/Data Structures
It calls `benchmark::internal::ParseBenchMinTime` with invalid inputs such as `abc`, `123ms`, `1z`, and `1hs`.

## Control Flow
In debug/assertion-enabled builds with gtest death-test support, each invalid parse is expected to terminate with a specific malformed-seconds message.

## Dependencies
The test depends on internal `benchmark_runner.h`, gtest death tests, and assertion-enabled benchmark checks.

## Integration Points
It covers the parser used by both min-time-as-seconds and min-time-as-iterations command-line handling.

## Risks
The test is compiled but effectively skipped when death tests, assertions, or debug checks are unavailable. Exact diagnostic strings are part of the assertion.

## Test/Build Signals
CMake registers `min_time_parse_gtest` under the gtest suite.

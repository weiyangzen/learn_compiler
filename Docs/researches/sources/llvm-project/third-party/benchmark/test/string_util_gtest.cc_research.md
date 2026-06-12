# Research: sources/llvm-project/third-party/benchmark/test/string_util_gtest.cc

## Purpose
This file tests internal string and numeric conversion utilities used by Google Benchmark.

## Important APIs/data structures
The tested APIs are `benchmark::stoul`, `benchmark::stoi`, `benchmark::stod`, `benchmark::StrSplit`, and `benchmark::HumanReadableNumber`. Parameterized tests use `std::tuple<double, benchmark::Counter::OneK, std::string>` to validate human-readable suffix formatting for base-1000 and base-1024 counters.

## Control flow
GoogleTest cases parse representative unsigned integers, signed integers, doubles, split strings, and verify exceptions for invalid inputs when exceptions are enabled. The parameterized fixture generates multiple `HumanReadableNumber` checks and matches the produced strings with GoogleMock regexes.

## Dependencies
It depends on internal `../src/string_util.h`, `../src/internal_macros.h`, GoogleTest, GoogleMock, and `benchmark::Counter::OneK` enum values.

## Integration points
These utilities are used by benchmark flag parsing, output formatting, and counter rendering. The human-readable checks connect directly to reporter tests for user counters and thousands scaling.

## Risks
The file has compact formatting in the `stoi` and `stod` tests, so future edits need care to avoid obscuring scope. Platform-specific `ULONG_MAX` branches cover 32-bit and 64-bit maximum parsing but not overflow behavior beyond the maximum.

## Test/build signals
Passing means internal conversions, string splitting, invalid-input exception behavior, and human-readable number suffixes remain stable. Failures may surface parser regressions or changed formatting precision.

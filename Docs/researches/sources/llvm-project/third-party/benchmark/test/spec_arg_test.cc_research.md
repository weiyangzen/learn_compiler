# Research: sources/llvm-project/third-party/benchmark/test/spec_arg_test.cc

## Purpose
This file tests that an explicit benchmark spec passed to `RunSpecifiedBenchmarks` overrides the `--benchmark_filter` command-line flag for that run.

## Important APIs/data structures
`TestReporter` derives from `benchmark::ConsoleReporter` and collects `report[0].run_name.function_name` for each reported run. The public filter APIs under test are `benchmark::GetBenchmarkFilter`, `benchmark::SetBenchmarkFilter`, and `benchmark::RunSpecifiedBenchmarks`.

## Control flow
`main` first verifies that `--benchmark_filter=BM_NotChosen` appears in `argv`, initializes benchmark flags, and confirms `GetBenchmarkFilter()` returns that value. It then calls `RunSpecifiedBenchmarks(&test_reporter, "BM_Chosen")`, checks that exactly one benchmark ran, and verifies the matched function name. Finally it tests the setter/getter pair with `golden_value`.

## Dependencies
The file depends on `benchmark/benchmark.h`, C string comparison, assertions, and stderr for diagnostics. It relies on the test harness invoking the executable with the required `--benchmark_filter=BM_NotChosen` argument.

## Integration points
The test protects the interaction between global benchmark flags and the programmatic benchmark-selection API. `BM_NotChosen` contains an assertion failure so accidental use of the flag filter instead of the explicit spec is immediately visible.

## Risks
The test assumes `ReportRuns` receives exactly one run at a time and that `run_name.function_name` contains the unadorned benchmark function name. Changes in reporting batching or name representation can require test updates even if filtering behavior remains correct.

## Test/build signals
Passing confirms command-line filter state is retained, explicit run specs override it for execution, and `SetBenchmarkFilter` updates the global filter value. Failure with exit code 1, 2, or 3 points to argument setup, run selection, or filter setter/getter behavior respectively.

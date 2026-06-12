# Research: sources/llvm-project/third-party/benchmark/test/link_main_test.cc

## Purpose
This minimal test verifies that users can link against `benchmark::benchmark_main` instead of defining their own `BENCHMARK_MAIN()`.

## Important APIs/Data Structures
It defines a single `BM_empty` benchmark and registers it with `BENCHMARK(BM_empty)`.

## Control Flow
The file has no `main`; the linked benchmark main library supplies initialization, execution, and shutdown.

## Dependencies
It depends only on `benchmark/benchmark.h` and the `benchmark::benchmark_main` target.

## Integration Points
This protects the CMake target that provides a reusable main function for benchmark executables.

## Risks
A failure here usually indicates link-target or exported-symbol problems rather than benchmark logic problems.

## Test/Build Signals
CMake builds it through `compile_benchmark_test_with_main(link_main_test)` and runs `link_main_test --benchmark_min_time=0.01s`.

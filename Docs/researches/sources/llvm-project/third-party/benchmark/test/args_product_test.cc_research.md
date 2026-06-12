# Research: sources/llvm-project/third-party/benchmark/test/args_product_test.cc

## Purpose
This test verifies that `ArgsProduct` expands argument cartesian products correctly while preserving explicitly supplied `Args` entries.

## Important APIs/Data Structures
`ArgsProductFixture` stores `expectedValues` and `actualValues` as sets of integer vectors. It uses `BENCHMARK_DEFINE_F`, `BENCHMARK_REGISTER_F`, `Args`, and `ArgsProduct`.

## Control Flow
Fixture `SetUp()` reads the four benchmark ranges from `State`, asserts the vector is expected, and records it. The destructor compares all observed values against the full expected set after all benchmark instances have run.

## Dependencies
The test depends on `<cassert>`, `<set>`, `<vector>`, `<iostream>`, and `benchmark/benchmark.h`.

## Integration Points
It exercises benchmark registration expansion and fixture setup behavior through the normal benchmark runner and `BENCHMARK_MAIN()`.

## Risks
The final completeness assertion is implemented in the fixture destructor, so failures surface after all registrations execute. Runtime cost scales with the product value because the loop uses the product of ranges.

## Test/Build Signals
`CMakeLists.txt` builds this with `compile_benchmark_test(args_product_test)` and runs it as `args_product_test --benchmark_min_time=0.01s`.

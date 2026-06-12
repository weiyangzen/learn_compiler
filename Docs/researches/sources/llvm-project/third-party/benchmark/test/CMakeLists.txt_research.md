# Research: sources/llvm-project/third-party/benchmark/test/CMakeLists.txt

## Purpose
This file is the central CMake test harness for the Google Benchmark third-party subtree. It builds executable tests, output-comparison tests, gtest tests, optional assembly tests, and optional coverage targets.

## Important APIs/Data Structures
Macros include `compile_benchmark_test`, `compile_benchmark_test_with_main`, `compile_output_test`, `benchmark_add_test`, `add_filter_test`, `compile_gtest`, and `add_gtest`. It also builds the static `output_test_helper` library.

## Control Flow
The script configures thread support, strips `NDEBUG` for assertion-based tests outside Debug builds, handles static-library definitions, probes optimization and warning flags, registers benchmark executables and CTest commands, conditionally builds C++03, gtest, assembly, and coverage targets.

## Dependencies
It depends on `benchmark::benchmark`, `benchmark::benchmark_main`, thread libraries, optional gmock/gtest, optional LLVM FileCheck, and coverage tools `gcov`, `lcov`, `genhtml`, and `ctest`.

## Integration Points
Every listed test source in this work item is either compiled directly here, linked through `output_test_helper`, or run by a macro declared here. It also wires command-line arguments such as `--benchmark_min_time`, filters, repetitions, and perf counters.

## Risks
Some tests rely on assertions being enabled; the script explicitly removes `NDEBUG` to preserve that. Optional suites are gated by CMake options, so local builds may omit gtest or assembly coverage. Shared-library tests on Windows need PATH adjustments.

## Test/Build Signals
CTest entries registered here are the main signal: benchmark smoke tests, output tests, gtests, assembly FileCheck tests, and coverage generation if the coverage build type and tools are available.

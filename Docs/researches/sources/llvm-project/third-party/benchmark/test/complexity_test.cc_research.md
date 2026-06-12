# Research: sources/llvm-project/third-party/benchmark/test/complexity_test.cc

## Purpose
This output test validates Big-O and RMS complexity reporting for constant, linear, N log N, automatic, lambda, and captured-argument complexity benchmarks.

## Important APIs/Data Structures
It uses `SetComplexityN`, `UseManualTime`, `Complexity`, `BENCHMARK_CAPTURE`, `ADD_CASES`, `SET_SUBSTITUTIONS`, and output-test regexes for console, JSON, and CSV.

## Control Flow
Benchmarks set deterministic manual iteration times as functions of N. Helper `AddComplexityTest` registers expected output patterns for aggregate BigO and RMS rows. `main()` delegates to `RunOutputTests`.

## Dependencies
The file depends on benchmark APIs, `output_test.h`, assertions, math, vectors, and manual-time support.

## Integration Points
It exercises complexity analysis, aggregate reporter rows, family/per-family metadata, and all three reporter formats.

## Risks
Auto complexity inference and floating output formatting can be sensitive to range choices and numeric tolerances. The file notes an auto big-O expectation for N log N.

## Test/Build Signals
CMake registers `complexity_benchmark` with `--benchmark_min_time=1000000x`, forcing explicit iteration counts for deterministic output.

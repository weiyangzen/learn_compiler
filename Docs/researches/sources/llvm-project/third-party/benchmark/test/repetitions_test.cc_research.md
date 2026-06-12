# Research: sources/llvm-project/third-party/benchmark/test/repetitions_test.cc

## Purpose
This output test validates explicit and command-line-driven repetitions plus aggregate rows in console, JSON, and CSV output.

## Important APIs/Data Structures
It defines `BM_ExplicitRepetitions` with `Repetitions(2)` and `BM_ImplicitRepetitions` with repetitions supplied by command line. It registers extensive `ADD_CASES` expectations.

## Control Flow
Expected cases cover per-repetition iteration rows, repetition indices, aggregate rows for mean/median/stddev, family metadata, and reporter-specific row formats. `main()` runs `RunOutputTests`.

## Dependencies
The file depends on benchmark APIs and `output_test.h`.

## Integration Points
It validates repetition scheduling, `ComputeStats()` aggregate output, reporter metadata, and command-line `--benchmark_repetitions`.

## Risks
The test is tightly coupled to reporter field order and aggregate naming. The CMake command supplies `--benchmark_repetitions=3`, which is required for implicit repetition expectations.

## Test/Build Signals
CMake registers `repetitions_benchmark` with `--benchmark_min_time=0.01s --benchmark_repetitions=3`.

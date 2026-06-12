# Research: sources/llvm-project/third-party/benchmark/src/statistics.h

## Purpose
This header declares the statistics functions used to convert repeated benchmark measurements into aggregate reporter runs.

## Important APIs/Data Structures
The exported declarations are `ComputeStats`, `StatisticsMean`, `StatisticsMedian`, `StatisticsStdDev`, and `StatisticsCV`. `ComputeStats` operates on vectors of `BenchmarkReporter::Run`.

## Control Flow
The header itself contains no implementation; it defines the contract that fewer than two non-errored runs produce no aggregate output and that aggregate functions return numeric summaries over vectors of samples.

## Dependencies
It includes `<vector>` and `benchmark/benchmark.h` and uses `BENCHMARK_EXPORT` for shared-library visibility.

## Integration Points
Runner code includes this header to obtain repetition aggregates. Reporter tests rely on the output shaped by the corresponding implementation in `statistics.cc`.

## Risks
Consumers must pass runs from a single benchmark family instance; the implementation checks consistency but callers still control grouping. Exported symbols are part of the library ABI.

## Test/Build Signals
Aggregation behavior is visible in output tests for repetitions and aggregate-only modes, and the CMake test suite registers a `statistics_gtest` target.

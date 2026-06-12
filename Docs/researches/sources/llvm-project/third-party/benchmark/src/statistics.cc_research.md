# Research: sources/llvm-project/third-party/benchmark/src/statistics.cc

## Purpose
This source computes aggregate statistics for repeated benchmark runs, including mean, median, sample standard deviation, coefficient of variation, and user-defined statistics.

## Important APIs/Data Structures
It defines `StatisticsMean`, `StatisticsMedian`, `StatisticsStdDev`, `StatisticsCV`, and `ComputeStats`. `ComputeStats` consumes `BenchmarkReporter::Run` records, `Run::statistics`, `Counter`, and `StatisticUnit`.

## Control Flow
Scalar helpers calculate aggregate values over vectors of doubles. `ComputeStats()` ignores skipped runs, requires at least two non-skipped runs, verifies all reports belong to the same benchmark and iteration count, collects real time, CPU time, and per-counter samples, preserves a common label only if identical across reports, and produces aggregate `Run` entries for each configured statistic.

## Dependencies
The file depends on algorithms, numeric operations, math functions, `benchmark/benchmark.h`, and internal `BM_CHECK` assertions.

## Integration Points
The benchmark runner calls `ComputeStats()` after repetitions. Reporter implementations consume the returned aggregate runs and display names such as `_mean`, `_median`, `_stddev`, and `_cv`.

## Risks
The function assumes all repetitions use the same iteration count and counter flags; mismatches are fatal checks. Time statistics are rescaled by `reports.size() / run_iterations`, while counters are not rescaled, so changing counter semantics requires care.

## Test/Build Signals
`repetitions_test.cc`, `report_aggregates_only_test.cc`, `display_aggregates_only_test.cc`, and `complexity_test.cc` validate aggregate output paths. Dedicated statistics gtests are also registered by `CMakeLists.txt`.

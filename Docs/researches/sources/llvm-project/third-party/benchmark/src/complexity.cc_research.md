# Research: sources/llvm-project/third-party/benchmark/src/complexity.cc

## Purpose
Computes Big-O and RMS aggregate reports from benchmark runs that provide complexity sizes.

## Important APIs/Data Structures
Implements `FittingCurve`, `GetBigOString`, `MinimalLeastSq` overloads, and `ComputeBigO`. Uses `LeastSq`, `BigO`, `ComplexityN`, `BenchmarkReporter::Run`, and `BigOFunc`.

## Control Flow
`ComputeBigO` gathers per-iteration real and CPU times from all reports, checks that each has `complexity_n`, fits either a user-provided lambda, a selected complexity, or the best automatic curve, then creates two aggregate runs: `BigO` and `RMS`.

## Dependencies
Depends on `complexity.h`, public benchmark API, `<algorithm>`, `<cmath>`, and `check.h`.

## Integration Points
`benchmark.cc` calls `ComputeBigO` once all runs in a benchmark family have completed. Console, CSV, and JSON reporters recognize `report_big_o` and `report_rms` fields in the generated runs.

## Risks
At least two runs are required. Missing `SetComplexityN` for complexity-enabled benchmarks triggers a check. The least-squares fit divides by the mean and fitting-curve sums, so degenerate data can produce unstable or undefined values. Automatic complexity chooses among a fixed set of curves.

## Test/Build Signals
Signals include expected Big-O labels and coefficients for known datasets, RMS output, lambda complexity support, real-time/manual-time selection behavior, and checks for insufficient or missing complexity data.

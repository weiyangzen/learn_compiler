# Research: sources/llvm-project/third-party/benchmark/src/complexity.h

## Purpose
Declares helpers for complexity analysis and Big-O reporting.

## Important APIs/Data Structures
Declares `ComputeBigO`, `LeastSq`, and `GetBigOString`. `LeastSq` stores `coef`, `rms`, and selected `BigO` complexity.

## Control Flow
No implementation flow is present. Callers provide a vector of `BenchmarkReporter::Run` records, and implementation returns aggregate run records when enough data exists.

## Dependencies
Depends on `<string>`, `<vector>`, and public `benchmark/benchmark.h` for `BigO`, `ComplexityN`, and reporter run types.

## Integration Points
Included by `benchmark.cc` for family aggregate computation and by reporters for Big-O string formatting.

## Risks
The header exposes only aggregate computation, not lower-level fitting helpers, so tests of internals must go through `ComputeBigO` or implementation-local functions. Consumers must ensure runs have compatible complexity metadata.

## Test/Build Signals
Signals include successful inclusion from reporter and runner code, aggregate generation for complexity benchmarks, and stable Big-O label strings.

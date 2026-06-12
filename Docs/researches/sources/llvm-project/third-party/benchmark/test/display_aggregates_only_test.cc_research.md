# Research: sources/llvm-project/third-party/benchmark/test/display_aggregates_only_test.cc

## Purpose
This test verifies that `DisplayAggregatesOnly()` affects console display while file reporter output still contains both repetition runs and aggregate rows.

## Important APIs/Data Structures
It registers `BM_SummaryRepeat` with `Repetitions(3)` and `DisplayAggregatesOnly()`, then uses `GetFileReporterOutput` and `SubstrCnt` from `output_test.h`.

## Control Flow
`main()` captures file reporter JSON output, counts occurrences of the base repeated benchmark name and aggregate suffixes, and fails with the full output if counts do not match expectations.

## Dependencies
The test depends on benchmark APIs, output-test helpers, string utilities, and file reporter support.

## Integration Points
It covers the distinction between display filtering and persisted reporter output for aggregate-only display mode.

## Risks
The test depends on exact JSON name formatting and count expectations. Any change to file reporter inclusion policy must update these counts.

## Test/Build Signals
CMake registers `display_aggregates_only_test` as an output test with `--benchmark_min_time=0.01s`.

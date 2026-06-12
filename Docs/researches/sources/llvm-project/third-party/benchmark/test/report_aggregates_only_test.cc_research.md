# Research: sources/llvm-project/third-party/benchmark/test/report_aggregates_only_test.cc

## Purpose
This test verifies that `ReportAggregatesOnly()` suppresses per-repetition file-reporter entries while preserving aggregate rows.

## Important APIs/Data Structures
It registers `BM_SummaryRepeat` with `Repetitions(3)` and `ReportAggregatesOnly()`, then uses `GetFileReporterOutput` and `SubstrCnt`.

## Control Flow
`main()` captures file reporter output and asserts the base repeated name appears only through aggregate rows: mean, median, stddev, and cv. On mismatch it prints the full captured output and exits with failure.

## Dependencies
The file depends on benchmark APIs, output-test helper functions, strings, and standard I/O.

## Integration Points
It covers the file reporter semantics for aggregate-only reporting, distinct from display-only aggregate behavior.

## Risks
Exact substring counts are tied to JSON name formatting and aggregate set membership. Changes to default statistics require updating the expectations.

## Test/Build Signals
CMake registers `report_aggregates_only_test` as an output test with `--benchmark_min_time=0.01s`.

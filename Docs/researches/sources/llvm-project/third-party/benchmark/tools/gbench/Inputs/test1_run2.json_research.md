# Research: sources/llvm-project/third-party/benchmark/tools/gbench/Inputs/test1_run2.json

## Purpose
This JSON fixture is the contender side for the main benchmark comparison tests. Its values are chosen to produce known faster, slower, equal, and mixed real/CPU deltas against `test1_run1.json`.

## Important APIs/data structures
It uses the same top-level `benchmarks` array and benchmark fields as `test1_run1.json`: timing fields, run metadata, optional labels, and aggregate metadata.

## Control flow
The fixture is loaded as data, sorted if needed, partitioned by matching benchmark names and time units, and compared row-by-row with the baseline fixture.

## Dependencies
It depends on the report utility's expectation that comparable rows contain `name`, `real_time`, `cpu_time`, and `time_unit`. It is semantically coupled to `test1_run1.json`.

## Integration points
`TestReportDifference` asserts the printed and structured diff output produced from this file. The pair also feeds the `OVERALL_GEOMEAN` calculation path.

## Risks
Numeric changes can invalidate many expected relative changes. Names must stay aligned with the baseline fixture or partitions disappear from the diff report. Time-unit mismatches intentionally affect comparability and must be changed carefully.

## Test/build signals
Passing tests confirm this contender fixture still produces the expected comparison table and geomean. Failures in diff-report tests usually point to fixture-value or comparison-algorithm drift.

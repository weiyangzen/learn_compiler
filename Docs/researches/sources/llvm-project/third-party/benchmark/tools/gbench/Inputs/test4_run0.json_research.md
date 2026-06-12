# Research: sources/llvm-project/third-party/benchmark/tools/gbench/Inputs/test4_run0.json

## Purpose
This fixture is the baseline side for testing percentage aggregate handling in comparison reports.

## Important APIs/data structures
It contains one benchmark named `whocares` with `run_type`, `aggregate_name`, `aggregate_unit`, `real_time`, `cpu_time`, `time_unit`, and `iterations`.

## Control flow
The fixture is loaded with `test4_run1.json`, partitioned by name and time unit, and compared as a single measurement.

## Dependencies
It depends on `report.get_difference_report` treating rows with timing fields as comparable regardless of aggregate metadata.

## Integration points
`TestReportDifferenceForPercentageAggregates` uses this file to ensure aggregate-unit metadata does not prevent normal time/CPU comparison output.

## Risks
Because there is only one row, any name or time-unit mismatch removes the comparison entirely. Numeric changes affect the expected `-0.5000` and `+0.5000` deltas.

## Test/build signals
Passing confirms percentage aggregate rows with timing fields can be compared and printed. Failures indicate metadata handling or fixture-value drift.

# Research: sources/llvm-project/third-party/benchmark/tools/gbench/Inputs/test4_run1.json

## Purpose
This fixture is the contender side for percentage aggregate comparison testing.

## Important APIs/data structures
It mirrors `test4_run0.json` with one `whocares` benchmark row containing aggregate metadata and timing fields.

## Control flow
Loaded with `test4_run0.json`, it provides the "other" timing values used by `calculate_change` for real and CPU time.

## Dependencies
It depends on matching `name` and `time_unit` with the baseline fixture and on JSON parsing by the standard library.

## Integration points
The fixture is used in `TestReportDifferenceForPercentageAggregates` to assert both structured diff output and pretty-printed output.

## Risks
Changing the single row's name or unit makes the report empty. Changing timing values changes the exact expected deltas.

## Test/build signals
Passing means the comparison code still handles this percentage aggregate case. Failure indicates either fixture mismatch or changed comparison semantics.

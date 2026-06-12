# Research: sources/llvm-project/third-party/benchmark/tools/gbench/Inputs/test3_run1.json

## Purpose
This fixture is the companion contender side for U-test comparison tests. It has differing repetition counts for some benchmark names to exercise unequal sample handling.

## Important APIs/data structures
The benchmark rows use `name`, `iterations`, `real_time`, `cpu_time`, `time_unit`, and optional `run_type`. The `short` benchmark has more samples than the baseline side, which tests all-sample U-test extraction and min-count measurement pairing.

## Control flow
`report.get_difference_report` pairs only the minimum number of rows for measurements while `calc_utest` uses both full sample lists for p-values. Output tests then verify warning text for fewer than optimal repetitions.

## Dependencies
It depends on `report.py` sample extraction and SciPy U-test behavior. It is coupled to `test3_run0.json` names and timing values.

## Integration points
Used by `TestReportDifferenceWithUTest` and related aggregate-only tests. It also feeds geomean calculation that excludes aggregate rows.

## Risks
Changing sample counts or values changes p-values and displayed deltas. Removing repeated names can make U-test assertions disappear.

## Test/build signals
Passing confirms the comparison tool handles unequal repetition counts and still reports U-test warnings and p-values as expected.

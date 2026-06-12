# Research: sources/llvm-project/third-party/benchmark/tools/gbench/Inputs/test3_run0.json

## Purpose
This fixture is one side of the U-test and multi-repetition comparison tests in `report.py`. It includes repeated benchmark names and aggregate/non-aggregate run-type data.

## Important APIs/data structures
Entries contain `name`, `iterations`, `real_time`, `cpu_time`, `time_unit`, and in some rows `run_type`. Repeated names such as `BM_Two` and `short` provide sample sets for Mann-Whitney U tests.

## Control flow
The fixture is loaded with `test3_run1.json`; `partition_benchmarks` groups rows by name, `get_difference_report` compares matching repetitions, and optional U-test logic computes p-values when enough samples exist.

## Dependencies
It depends on valid JSON and the statistical path in `scipy.stats.mannwhitneyu` through `report.calc_utest`.

## Integration points
`TestGetUniqueBenchmarkNames` verifies ordering of unique names from this fixture. U-test report tests use it to validate p-value lines and aggregate-only display behavior.

## Risks
Changing row order affects unique-name tests. Changing repetition counts affects whether U-test output is produced and whether warnings about recommended repetitions appear.

## Test/build signals
Passing means repeated-name grouping, unique-name preservation, U-test thresholds, and comparison output remain stable for this synthetic dataset.

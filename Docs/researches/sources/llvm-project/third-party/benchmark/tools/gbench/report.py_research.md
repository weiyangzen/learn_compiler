# Research: sources/llvm-project/third-party/benchmark/tools/gbench/report.py

## Purpose
This module computes and formats benchmark comparison reports. It provides relative time/CPU deltas, optional Mann-Whitney U-test output, geomean summaries, filtering helpers, and unit tests for those behaviors.

## Important APIs/data structures
Core APIs include `calculate_change`, `filter_benchmark`, `get_unique_benchmark_names`, `partition_benchmarks`, `calculate_geomean`, `calc_utest`, `get_difference_report`, and `print_difference_report`. Report entries are dictionaries containing `name`, `label`, `measurements`, `time_unit`, `run_type`, `aggregate_name`, and `utest`.

## Control flow
Comparison starts by partitioning two benchmark JSON objects by shared name and compatible time unit. For each partition, paired rows produce relative real-time and CPU-time measurements. If requested, all samples feed `mannwhitneyu`. After all partitions, the module appends `OVERALL_GEOMEAN` when both sides have non-aggregate timings. Formatting then emits a fixed-width table and optional U-test rows with color codes.

## Dependencies
It depends on Python `copy`, `os`, `random`, `re`, `unittest`, NumPy `array`, SciPy `gmean`, and SciPy `mannwhitneyu`. Embedded tests depend on JSON fixtures in `tools/gbench/Inputs`.

## Integration points
`compare.py` is the main caller. `util.sort_benchmark_results` prepares deterministic input order for this module. The fixture files validate standard differences, family filtering, U-test handling, sorting, percentage aggregate comparison, and many-repetition p-values.

## Risks
`calculate_change` has special zero handling that affects interpretation of changes from zero. Partitioning silently skips rows without timing fields or compatible units. U-test results are only considered optimal at nine or more repetitions. Formatting tests are sensitive to exact rounding, column layout, and SciPy p-value behavior.

## Test/build signals
Running this file as a script executes the embedded unittest suite. Passing tests show stable diff JSON, printed tables, geomean calculation, filtering, sorting assumptions, and U-test behavior against the bundled fixtures.

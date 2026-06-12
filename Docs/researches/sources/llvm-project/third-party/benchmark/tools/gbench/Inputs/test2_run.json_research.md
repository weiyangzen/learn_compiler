# Research: sources/llvm-project/third-party/benchmark/tools/gbench/Inputs/test2_run.json

## Purpose
This JSON fixture supports comparison between two benchmark families selected from one result set. It provides names that match regex filters for `BM_Zero` and `BM_One` families, including prefixed and argument-suffixed variants.

## Important APIs/data structures
Entries include `name`, `iterations`, `real_time`, `cpu_time`, and `time_unit`. The names are structured so `filter_benchmark` can rewrite matching parts to a common replacement.

## Control flow
The fixture is loaded once, filtered into two derived JSON objects, rewritten with a shared replacement name, and then compared by `get_difference_report`.

## Dependencies
It depends on Python regex behavior in `report.filter_benchmark` and timing-field expectations in `report.partition_benchmarks`.

## Integration points
`TestReportDifferenceBetweenFamilies` uses this file to test family filtering, name replacement, ordering, and geomean calculation for filtered comparisons.

## Risks
Renaming benchmarks can break regex matches or expected replacement results. Numeric changes affect the asserted `-0.5000` deltas and geomean output.

## Test/build signals
Passing indicates filtered family comparison still maps benchmark names correctly and computes expected differences. Failures often isolate to `filter_benchmark` semantics or fixture naming.

# Research: sources/llvm-project/third-party/benchmark/tools/gbench/Inputs/test1_run1.json

## Purpose
This JSON fixture is the baseline side for comparison tests in `gbench.report`. It contains synthetic benchmark results covering equal times, faster/slower cases, percentage changes, time-unit handling, labels, and aggregate rows.

## Important APIs/data structures
The file follows the Google Benchmark JSON shape with a top-level `benchmarks` array. Entries use fields such as `name`, `run_name`, `run_type`, `aggregate_name`, `iterations`, `real_time`, `cpu_time`, `time_unit`, `label`, `big_o`, coefficients, and `rms`.

## Control flow
The file has no executable control flow. It is loaded by `json.load`, sorted or partitioned by `gbench.util`/`gbench.report`, and paired with `test1_run2.json` to compute relative changes and overall geomean.

## Dependencies
It depends only on valid JSON syntax and the schema assumptions in `report.py`, especially `real_time`, `cpu_time`, and `time_unit` for comparable benchmark rows.

## Integration points
`TestReportDifference` loads this fixture with `test1_run2.json` to assert pretty-printed rows and exact diff-report data. It also exercises label preservation and filtering out non-comparable aggregate complexity rows.

## Risks
Changing any numeric value or benchmark order changes expected deltas and geomean assertions in `report.py`. Adding unsupported schema versions or removing timing fields would make some rows non-comparable.

## Test/build signals
When tests pass, this fixture continues to model the baseline values expected by report-difference tests. JSON parse errors or assertion changes in the companion tests indicate fixture drift.

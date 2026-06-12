# Research: sources/llvm-project/third-party/benchmark/tools/gbench/Inputs/test4_run.json

## Purpose
This fixture tests sorting of benchmark results by family, per-family instance, run type, and repetition index.

## Important APIs/data structures
Entries include `name`, `family_index`, `per_family_instance_index`, `run_type`, `repetition_index`, and `aggregate_name`. Names are deliberately numbered in the expected sorted order.

## Control flow
`TestReportSorting` repeatedly shuffles the `benchmarks` array, calls `util.sort_benchmark_results`, and checks that sorted names match the fixture's intended ordering.

## Dependencies
It depends on the stable sort sequence implemented in `gbench.util.sort_benchmark_results`.

## Integration points
This fixture validates ordering before comparison reports are generated, ensuring repeated and aggregate rows are presented deterministically.

## Risks
Any metadata change can alter sorting behavior or expected names. The fixture does not include timing values because it is specialized for sort metadata, not diff computation.

## Test/build signals
Passing means result sorting remains deterministic under random input order. Failures point to sort-key changes or fixture metadata drift.

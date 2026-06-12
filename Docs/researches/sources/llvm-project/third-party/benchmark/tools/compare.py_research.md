# Research: sources/llvm-project/third-party/benchmark/tools/compare.py

## Purpose
This script is the command-line entry point for comparing Google Benchmark outputs. It supports comparing two benchmark files, two filters from one file, or filtered results from two files.

## Important APIs/data structures
Key functions are `check_inputs`, `create_parser`, and `main`. The CLI has modes `benchmarks`, `filters`, and `benchmarksfiltered`, plus options `--display_aggregates_only`, `--no-color`, `--dump_to_json`, `--no-utest`, and `--alpha`. It delegates data loading to `gbench.util` and diff computation/printing to `gbench.report`.

## Control flow
`main` parses arguments, derives baseline and contender inputs plus optional filters, validates input combinations, appends display flags when requested, runs or loads JSON through `util.run_or_load_benchmark`, optionally rewrites filtered names through `report.filter_benchmark`, computes the difference report, prints formatted lines, and optionally dumps JSON.

## Dependencies
It depends on Python `argparse`, `json`, `os`, `sys`, `unittest`, package `gbench`, and modules `gbench.report` and `gbench.util`. U-test help text imports constants from `report`.

## Integration points
The script is the user-facing wrapper over `tools/gbench/report.py` and `tools/gbench/util.py`. Embedded `TestParser` unit tests validate argument parsing against fixture JSON files under `tools/gbench/Inputs`.

## Risks
When both inputs are executables, a shared `--benchmark_out` path can be overwritten; the script warns but does not prevent it. When both inputs are JSON, most benchmark flags have no effect; the script warns about those. It exits on unsupported output formats other than JSON.

## Test/build signals
Parser unit tests cover modes, aggregate-only display, U-test flags, alpha, and remainder arguments. A functional run should print a comparison heading and formatted difference table; `--dump_to_json` should emit the internal diff report.

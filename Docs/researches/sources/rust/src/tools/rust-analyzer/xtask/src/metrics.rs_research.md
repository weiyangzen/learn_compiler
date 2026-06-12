# Research: sources/rust/src/tools/rust-analyzer/xtask/src/metrics.rs

## Purpose
This file collects rust-analyzer performance metrics for builds, rustc test runs, and analysis-stats workloads.

## Important APIs/Data Structures
`flags::Metrics::run` is the entry point. Internal `Metrics` stores host info, timestamp, repository revision, rustc-perf revision, and a map of metric name to `(value, unit)`. `Host` stores OS, CPU, and memory strings.

## Control Flow
`run` ensures a pinned `rustc-perf` checkout, sets `RA_METRICS=1`, executes requested or all measurements, writes `target/<name>.json`, and prints debug output. Measurement helpers build rust-analyzer, clone a pinned Rust source for rustc tests, run `analysis-stats`, parse `METRIC:name:value:unit` lines, and record results.

## Dependencies
It depends on `xshell`, `write-json`, filesystem/time APIs, `anyhow`, and metric flag types.

## Integration Points
Metrics output can be consumed by performance dashboards or manual comparisons. It requires a release rust-analyzer binary for analysis-stats and rustc-tests measurements.

## Risks
It clones external repositories and may overwrite/reset `target/metrics/rustc-perf`. Some measurements assume paths exist and release binaries have been built. Host detection is Linux-specific and returns unknown elsewhere.

## Test/Build Signals
Run `cargo xtask metrics` or a specific measurement. The JSON output in `target/*.json` and parsed metrics are the primary signals.

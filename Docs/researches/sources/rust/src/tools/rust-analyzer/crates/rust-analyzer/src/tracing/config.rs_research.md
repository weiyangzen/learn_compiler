# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/tracing/config.rs

## Purpose
This file initializes rust-analyzer tracing, logging, chalk tracing, hierarchical profiling, and JSON profiling. It centralizes environment-driven tracing behavior behind a single `Config<T>::init` entry point.

## Important APIs and Data Structures
`Config<T>` holds a writer, main tracing filter, optional chalk filter, optional `RA_PROFILE` filter, and optional `RA_PROFILE_JSON` filter. `init` creates `tracing_subscriber` layers and installs a global subscriber.

## Control Flow
`init` parses the main filter into `Targets`, builds a formatting layer with local RFC3339 time when available, and conditionally adds a chalk `HierarchicalLayer`, `hprof::SpanTree`, and `json::TimingLayer`. JSON profiling filters spans by name through `JsonFilter::from_spec`. The final subscriber is a `Registry` with all active layers.

## Dependencies
It uses `tracing_subscriber`, `tracing_tree`, `tracing_appender`-compatible writers through `MakeWriter`, `anyhow`, and local tracing modules `hprof` and `json`.

## Integration Points
Slow tests initialize this via `rust_analyzer::tracing::Config` with `TestWriter`. Production initialization likely passes stderr or a file writer and env-derived filter strings.

## Risks
`set_global_default` can only succeed once per process. Invalid filters fail initialization. Disabled optional layers are represented with `LevelFilter::OFF` workarounds, so layer type compatibility shapes the implementation.

## Test/Build Signals
Compilation verifies layer composition and filter types. Runtime signals include successful server startup with `RA_LOG`, `CHALK_DEBUG`, `RA_PROFILE`, and `RA_PROFILE_JSON` set to valid and invalid values.

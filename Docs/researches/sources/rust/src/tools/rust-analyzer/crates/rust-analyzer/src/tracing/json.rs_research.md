# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/tracing/json.rs

## Purpose
This file exports tracing span durations as newline-delimited JSON. It provides a simpler profiling output than the hierarchical profiler, suitable for tools that consume structured timing records.

## Important APIs and Data Structures
`TimingLayer<S, W>` is a `tracing_subscriber::Layer` parameterized by subscriber and writer. `JsonData` stores span name and start time in span extensions. `JsonFilter` parses the user spec into an optional set of allowed span names.

## Control Flow
When a span is created, `on_new_span` records `JsonData`. Events are ignored. When a span closes, `on_close` removes the data, computes elapsed milliseconds, serializes `{ name, elapsed_ms }`, appends a newline, and writes through `MakeWriter`.

## Dependencies
It uses `tracing`, `tracing_subscriber`, `serde_json`, `serde_derive`, `ide_db::FxHashSet`, and standard `Instant`/`Write`.

## Integration Points
`tracing/config.rs` constructs this layer when `RA_PROFILE_JSON` is present and wraps it with a metadata filter that allows only spans and optional names.

## Risks
Writes use `expect`, so serialization or writer failures panic. The layer records wall-clock elapsed time rather than CPU time. It emits one flat record per closed span, so parent-child relationships must be reconstructed elsewhere if needed.

## Test/Build Signals
Compilation validates the layer and serialization shape. Runtime checks should set `RA_PROFILE_JSON=*` or selected names and confirm stderr receives valid JSON lines for closed spans only.

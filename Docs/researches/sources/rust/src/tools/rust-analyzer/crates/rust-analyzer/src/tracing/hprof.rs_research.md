# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/tracing/hprof.rs

## Purpose
This file implements a tracing subscriber layer that records span timings and prints a hierarchical profile tree. It is used by `RA_PROFILE` to diagnose expensive rust-analyzer operations.

## Important APIs and Data Structures
`SpanTree<S>` is the layer. `WriteFilter` stores max depth and minimum duration. `Data` is attached to live spans and records start time, fields, and children. `Node` is the closed-span tree with name, fields, call count, duration, and child nodes.

## Control Flow
`SpanTree::new` parses a profile spec and creates a metadata filter for span name, level, and target exclusions. `on_new_span` records `Data` in span extensions. `on_close` removes the data, turns it into a `Node`, appends it to the parent, or aggregates and prints it if it is a root. `Node::aggregate` folds same-name sibling spans recursively.

## Dependencies
It depends on `tracing`, `tracing_subscriber`, `rustc_hash::FxHashSet`, standard timing, and span field visitors.

## Integration Points
`tracing/config.rs` installs this layer when `profile_filter` is set. `init(spec)` is a standalone helper for scoped profiling in tests or tools.

## Risks
The layer unwraps extension data and parent data, assuming tracing lifecycle consistency. Filtering at write time means retained child data can still cost memory. Aggregating only by span name can merge spans with different fields.

## Test/Build Signals
Build verifies the `Layer` implementation. Runtime validation is done by setting `RA_PROFILE=*`, `name|other`, `*@depth`, and `*>ms` and inspecting stderr output for expected filtering and aggregation.

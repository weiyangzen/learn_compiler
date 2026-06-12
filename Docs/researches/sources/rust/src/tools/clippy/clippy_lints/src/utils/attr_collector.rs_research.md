# Research: sources/rust/src/tools/clippy/clippy_lints/src/utils/attr_collector.rs

## Purpose
This utility pass collects all AST attribute spans and stores them in shared storage for later Clippy components.

## Important APIs/Data Structures
- `AttrStorage` wraps an `Arc<OnceLock<Vec<Span>>>`.
- `AttrCollector` owns the shared storage and a temporary `attrs` vector.
- `check_attribute` records each attribute span; `check_crate_post` publishes the vector.

## Control Flow
During early lint traversal, every attribute's span is pushed into `attrs`. At crate end, `mem::take` moves the collected spans into the shared `OnceLock`, which is expected to be set only once.

## Dependencies
It uses rustc AST attributes/crate hooks, early lint pass APIs, `Span`, `Arc`, `OnceLock`, and `mem::take`.

## Integration Points
The collector has no lint diagnostics; it is an infrastructure pass registered with an empty lint list. Other passes can clone `AttrStorage` and read the finalized span list after early traversal.

## Risks
The `OnceLock::set(...).expect(...)` enforces a single crate-post call; duplicate registration would panic. Storage consumers must account for timing, since data is only complete after crate post.

## Test/Build Signals
Tests should ensure attributes from items, statements, expressions, and crate-level positions are collected once. Build signals are early lint trait or AST attribute API changes.

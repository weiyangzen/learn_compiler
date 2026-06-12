# Research: sources/rust-clippy/clippy_lints/src/utils/attr_collector.rs

## Purpose

`utils/attr_collector.rs` defines a no-lint early pass that collects every AST attribute span in a crate and stores the spans in shared storage for later consumers.

## Important APIs and Data Structures

- `AttrStorage` wraps an `Arc<OnceLock<Vec<Span>>>` so collected spans can be shared after the pass.
- `AttrCollector` owns mutable collection state during traversal.
- `AttrCollector::new()` wires a storage handle into the pass.

## Control Flow

`check_attribute()` pushes each attribute's span into `attrs`. `check_crate_post()` moves the collected vector into `AttrStorage` with `OnceLock::set()` and expects the pass to run only once.

## Dependencies

The file depends on rustc AST attributes and crate hooks, early lint pass APIs, `Span`, `Arc`, `OnceLock`, and `mem::take`.

## Integration Points

It integrates as an `EarlyLintPass` with no lint declarations, intended as infrastructure for other Clippy code that needs source attribute spans. The shared `OnceLock` lets later passes read immutable collected data.

## Risks

The pass assumes single finalization; a second `check_crate_post()` would panic. It stores only spans, not attribute contents, so consumers must recover or correlate details elsewhere. Since it runs early, later macro-expanded attributes may not be represented depending on rustc traversal behavior.

## Test and Build Signals

Useful tests or integration checks should confirm that crate-level, item-level, and nested attributes are captured once and that consumers see the same vector after crate traversal. Build signals are compatibility with `EarlyLintPass::check_attribute` and `OnceLock` sharing.

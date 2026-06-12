# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_noop_waker.rs

## Purpose
Detects empty manual implementations of `std::task::Wake` and recommends using `Waker::noop()`.

## Important APIs/Data Structures
`MANUAL_NOOP_WAKER` is implemented by `ManualNoopWaker { msrv }`. The lint examines `ItemKind::Impl`, trait references, `ImplItemKind::Fn`, and function bodies.

## Control Flow
`check_item` filters for impl blocks whose trait resolves to the diagnostic item `Wake` and whose MSRV supports `WAKER_NOOP`. It iterates every impl item; if any function body is not an empty block, it returns without linting. If all functions are empty, it emits a help diagnostic on the `Wake` trait path.

## Dependencies
Uses `clippy_utils::is_empty_block`, diagnostic item lookup for `Wake`, MSRV configuration, HIR item access through `tcx.hir_node_by_def_id`, and simple Clippy diagnostics.

## Integration Points
This is a late item lint. It does not construct an automatic replacement because changing call sites from an `Arc<Wake>` implementation to `Waker::noop()` requires broader context.

## Risks
An empty `Wake` impl may exist for trait-bound or type-identity reasons, not only for constructing noop wakers. The diagnostic is advisory help rather than a machine-applicable edit.

## Test/Build Signals
Tests should include empty `wake` and `wake_by_ref`, non-empty bodies, unrelated traits named `Wake`, unsupported MSRV, and impls with only defaulted or additional methods.

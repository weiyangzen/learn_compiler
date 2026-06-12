# Research: sources/rust/library/core/src/sync/mod.rs

## Purpose

`sync/mod.rs` is the top-level `core::sync` module. It declares synchronization primitives available in `core`, currently exposing atomic operations and the unstable `SyncView` wrapper.

The file is intentionally small: it owns module boundaries and public reexports rather than implementing synchronization behavior directly.

## Important APIs/Data Structures

- `pub mod atomic;` exposes `core::sync::atomic`, including atomic types, `Ordering`, and fence functions.
- `mod sync_view;` keeps the implementation of `SyncView` private to this module.
- `pub use sync_view::SyncView;` reexports `SyncView` behind the unstable `exclusive_wrapper` feature.

## Control Flow

Compilation enters this module when `core::sync` is built. The `atomic` submodule is public and stable from Rust 1.0. The `sync_view` submodule is compiled as a private implementation module, then `SyncView` is selectively reexported as an unstable API.

There is no runtime control flow in this file. Its behavior is entirely compile-time module resolution, stability annotation, and reexport visibility.

## Dependencies

- `sources/rust/library/core/src/sync/atomic.rs` provides the stable atomic module.
- `sources/rust/library/core/src/sync/sync_view.rs` provides the unstable `SyncView` type.
- Rust stability attributes, especially `#[stable(feature = "rust1", since = "1.0.0")]` and `#[unstable(feature = "exclusive_wrapper", issue = "98407")]`, control API exposure.

## Integration Points

- This file is the integration point for all `core::sync::*` paths.
- `std::sync::atomic` and other standard-library surfaces rely on the public atomic module defined here.
- Feature-gated users reach `SyncView` through `core::sync::SyncView`, not through the private `sync_view` module path.
- Rustdoc module documentation for `core::sync` starts here and links to submodule docs.

## Risks

- Reexport stability must match the implementation stability. Accidentally stabilizing or hiding `SyncView` would change public API.
- Adding new synchronization primitives here affects `core`'s platform and `no_std` guarantees.
- Because the file is a module boundary, incorrect visibility can either leak implementation details or make intended APIs unreachable.

## Test/Build Signals

- Building `core` validates that both submodules resolve and that stability attributes are accepted.
- Rustdoc should show `atomic` as stable and `SyncView` only as unstable behind `exclusive_wrapper`.
- Feature-gated compile tests should verify `core::sync::SyncView` is unavailable on stable code but usable with the feature enabled.

# Research: sources/rust/library/alloc/src/collections/mod.rs

## Purpose

`collections/mod.rs` is the top-level `alloc::collections` module. It declares collection submodules, re-exports stable collection types, exposes B-tree map/set wrapper modules, defines collection allocation error types, and provides the hidden `SpecExtend` trait used for internal `Extend` specialization.

## Important APIs and Data Structures

- Public modules gated by `not(no_global_oom_handling)` include `binary_heap`, `linked_list`, and `vec_deque`; `btree` is private with public wrapper modules `btree_map` and `btree_set`.
- Public re-exports include `BinaryHeap`, `BTreeMap`, `BTreeSet`, `LinkedList`, and `VecDeque` when not compiling tests.
- `TryReserveError` is the stable error returned by collection `try_reserve` methods.
- `TryReserveErrorKind` is the unstable detail enum with `CapacityOverflow` and `AllocError { layout, non_exhaustive }`.
- `SpecExtend<I: IntoIterator>` is a hidden trait that enables collection-specific extension specialization.

## Control Flow

Compilation is heavily configuration-driven. In normal non-test builds, this module declares real collection modules, imports formatting/allocation types, defines `TryReserveError` and `TryReserveErrorKind`, implements conversions and display/error traits, and re-exports collection types. In test builds, error types are re-exported from `realalloc::collections`.

`TryReserveError::kind` returns a cloned `TryReserveErrorKind`. `From<TryReserveErrorKind>` wraps a kind into `TryReserveError`, while `From<LayoutError>` maps layout construction failures to `CapacityOverflow`. `Display` prints a stable top-level message and appends a reason based on the stored kind.

## Dependencies

The module depends on child collection modules, `core::fmt::Display`, `core::error::Error`, `crate::alloc::{Layout, LayoutError}`, and the `realalloc` crate during tests. Many declarations are gated by `not(no_global_oom_handling)` and `not(test)`.

It also relies on feature stability attributes for public API tracking, const trait implementations for unstable const contexts, and specialization for `SpecExtend` consumers.

## Integration Points

This module is the public facade for `alloc::collections`. Downstream code reaches collection types through these re-exports and wrapper modules. `TryReserveError` is shared across allocation-reserving collection methods, including vector-like and map-like collections.

`SpecExtend` is consumed by collection implementations such as `LinkedList` to provide optimized extension paths while keeping the trait hidden from public docs.

## Risks

Configuration boundaries are the main risk. Public re-exports, test substitutes, and OOM-handling gates must stay aligned so collection code compiles in `alloc`, `alloctests`, no-global-OOM, and normal standard-library builds.

`TryReserveErrorKind` is unstable and non-exhaustive in spirit; exposing too much allocator detail or changing display text can affect diagnostics and tests. `LayoutError` conversion must remain conservative because layout construction failure is treated as capacity overflow.

## Test and Build Signals

Build signals include successful `alloc` and test crate compilation with `cfg(test)`, `cfg(not(test))`, and `cfg(not(no_global_oom_handling))` combinations. API signals include stable access to collection re-exports, correct `try_reserve` error formatting, and internal users resolving `SpecExtend`.

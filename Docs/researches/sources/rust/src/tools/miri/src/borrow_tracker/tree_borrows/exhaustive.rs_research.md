# Research: sources/rust/src/tools/miri/src/borrow_tracker/tree_borrows/exhaustive.rs

## Purpose

`exhaustive.rs` provides tiny exhaustive-enumeration utilities for Tree Borrows tests. It lets tests iterate over every value of finite types and finite product/container combinations without hand-writing nested loops.

## Important APIs/data structures

- `Exhaustive` is a trait with `fn exhaustive() -> Box<dyn Iterator<Item = Self>>`.
- `precondition!` is a test helper macro that skips the current iteration when a condition is false.
- Implementations cover `!`, `()`, `bool`, `Option<T>`, pairs, and arrays of length 1 through 5.

## Control flow

Base implementations yield zero, one, or two values. Generic implementations combine iterators with `chain`, `map`, and `flat_map`, cloning earlier dimensions as needed to produce Cartesian products. The `precondition!` macro expands to a `continue`, so it is meant for loop-heavy exhaustive test bodies.

## Dependencies

This file uses only standard iterator APIs. It is compiled under `#[cfg(test)]` from `tree_borrows/mod.rs`, and tests in `perms.rs` implement `Exhaustive` for Tree Borrows-specific types.

## Integration points

The permission-model tests use this trait to enumerate `PermissionPriv`, public `Permission`, `AccessKind`, `AccessRelatedness`, booleans for protector state, and tuples/arrays of those values. That enables exhaustive checks for idempotence, reachability order, SIFA correctness, and strongest local access summaries.

## Risks

The trait boxes iterators and clones intermediate values, which is acceptable for tests but unsuitable for hot runtime paths. Adding larger arrays or larger finite domains can quickly multiply test cases. The `precondition!` macro assumes use inside loops and can be surprising outside that context.

## Test/build signals

Signals are test-only builds of Tree Borrows, especially the exhaustive permission tests in `perms.rs`. Failures usually indicate a broken finite-domain implementation, an invalid test precondition, or a permission-state invariant change that needs corresponding test updates.

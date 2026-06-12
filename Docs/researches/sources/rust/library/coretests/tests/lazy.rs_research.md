# Research: sources/rust/library/coretests/tests/lazy.rs

## Purpose
This file tests `core::cell::OnceCell` and `LazyCell` behavior, including initialization, mutation access, drop handling, conversions, equality, type inference, force mutation, aliasing, reentrant initialization, and drop checking.

## Important APIs/Data Structures
Important APIs are `OnceCell`, `LazyCell`, `get`, `set`, `get_mut`, `into_inner`, `force_mut`, `from`, `PartialEq`, and drop-counting helper structs. Atomics are used to track initialization/drop events.

## Control Flow
Tests initialize cells through different paths, inspect or mutate stored values, and assert state transitions. Drop tests count destruction for initialized and empty cells. Reentrant and aliasing tests probe safety-sensitive behavior around initialization callbacks and references.

## Dependencies
The file depends on `core::cell`, `core::sync::atomic`, and panic/drop semantics.

## Integration Points
It is included by the crate root as `mod lazy;` and protects single-assignment and lazy-initialization primitives in core.

## Risks
Risks include double initialization, missed drops, unsound aliasing through mutable access, reentrant initialization bugs, and incorrect trait implementations.

## Test/Build Signals
Passing tests signal that lazy cell primitives preserve initialization state, ownership, and drop invariants.

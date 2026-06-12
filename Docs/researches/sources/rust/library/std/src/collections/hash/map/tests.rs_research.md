# Research: sources/rust/library/std/src/collections/hash/map/tests.rs

## Purpose

This file is the unit-test coverage for `std::collections::hash_map::HashMap`. It exercises construction, capacity behavior, insertion/removal semantics, iterator contracts, entry APIs, drop behavior, fallible allocation, array conversion, and const hasher construction.

## Important APIs/Data Structures

- Imports `HashMap` and `Entry::{Occupied, Vacant}` from the sibling map module under test.
- Uses `TryReserveErrorKind::{CapacityOverflow, AllocError}` to validate `try_reserve` errors.
- Uses `BuildHasher`, `BuildHasherDefault`, `DefaultHasher`, and `RandomState` for hasher-related tests.
- Defines a `Droppable` key/value helper plus thread-local `DROP_VECTOR` to track clone/drop balance.
- The nested `test_extract_if` module defines an `EqSorted` iterator extension for order-insensitive comparison of extracted key/value pairs.

## Control Flow

The tests are organized as many small `#[test]` functions. Basic tests construct maps, perform operations, and assert length/capacity/content invariants immediately. Larger state-machine tests repeatedly insert and remove ranges of integer keys, including forward and reverse removal, to detect internal table corruption. Drop tests create tracked keys and values, remove subsets, partially consume `into_iter`, and then assert all tracked instances eventually drop. Entry tests branch on `Vacant` and `Occupied` cases and verify insertion, mutation, removal, key access, and corruption resistance. `test_extract_if` covers empty, keep-all, remove-all, mutate-and-keep, mutate-and-remove, panic-in-drop, predicate panic, and reuse-after-panic scenarios.

## Dependencies

The file depends on the local HashMap API and standard test support only: `rand::Rng`, `crate::test_helpers::test_rng`, `crate::cell::RefCell`, `crate::panic::{catch_unwind, AssertUnwindSafe}`, atomics, and assertion helpers. It also imports `realstd::collections::TryReserveErrorKind` to match public error kinds.

## Integration Points

These tests integrate with the hash map implementation exposed through the enclosing module. They cover visible contracts that also affect `HashSet`, because `HashSet` is implemented on top of hash table behavior shared with maps. The const hasher tests protect the ability to construct maps in const/static contexts with deterministic hashers.

## Risks

- Tests assume arbitrary iteration order only where the code accounts for it; any new assertion that expects a fixed order would be fragile.
- Panic and drop tests are sensitive to unwind support and exact iterator cleanup behavior.
- `test_try_reserve` intentionally attempts extreme reservations and is ignored under Miri and Android because OOM signaling is platform-sensitive.
- Tests involving non-overwriting insertion and complex keys protect subtle behavior where equality does not imply the stored key object should be replaced.

## Test/Build Signals

The file itself is a test suite. Build signals include `#[test]`, `#[should_panic]`, `#[cfg_attr(miri, ignore)]`, Android ignore on OOM testing, and unwind-required ignores in `extract_if` panic tests. Successful execution indicates the HashMap public API, iterator lengths/size hints, entry API, reserve/shrink behavior, and panic/drop cleanup remain compatible with standard-library expectations.

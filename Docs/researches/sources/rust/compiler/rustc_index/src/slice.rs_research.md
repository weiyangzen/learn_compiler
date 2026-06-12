# Research: sources/rust/compiler/rustc_index/src/slice.rs

## Purpose

This file implements `IndexSlice<I, T>`, a transparent borrowed slice wrapper indexed by a typed `Idx` rather than raw `usize`.

## Important APIs/Data Structures

`IndexSlice` exposes `from_raw`, `from_raw_mut`, `empty`, `len`, `next_index`, iteration, typed indices, `last_index`, `swap`, `copy_within`, `get`, `get_mut`, `pick2_mut`, `pick3_mut`, `binary_search`, and `invert_bijective_mapping`. It implements typed `Index` and `IndexMut` through `IntoSliceIdx`.

## Control Flow

Raw slices are cast to `IndexSlice` using `repr(transparent)` pointer casts. Iteration and indexing convert typed indices to `usize`. `pick2_mut` and `pick3_mut` use `slice::get_disjoint_mut` to safely return multiple mutable references or panic with explicit messages.

## Dependencies

The file depends on `Idx`, `IndexVec`, `IntoSliceIdx`, standard slice traits, `SliceIndex`, range bounds, and `GetDisjointMutError`.

## Integration Points

`IndexVec` dereferences to `IndexSlice`, so this file provides most borrowed-container methods used by compiler typed-index maps. `invert_bijective_mapping` supports permutation-like typed maps.

## Risks

The unsafe casts depend on the `repr(transparent)` layout over `[T]`. `pick2_mut` and `pick3_mut` intentionally panic for duplicate or out-of-bounds indices. `invert_bijective_mapping` uses debug assertions rather than full runtime validation.

## Test/Build Signals

Signals come from `IndexVec` tests, downstream typed indexing usage, and compiler builds that rely on disjoint mutable access without borrow-checker workarounds.

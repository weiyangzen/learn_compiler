# Research: sources/rust/library/alloctests/tests/sort/ffi_types.rs

## Purpose
Defines large and FFI-shaped sortable types used by sort tests to exercise comparison and movement of nontrivial value layouts.

## Important APIs/Data Structures
`FFIOneKibiByte` stores a one-kibibyte byte array and exposes constructors/comparison by a key field. `F128` models a 128-bit floating-like sortable value. Both implement `PartialOrd`/`Ord`, with `F128` also implementing `Eq` as needed for test sorting.

## Control Flow
Sort tests construct these values, compare them through their trait implementations, and move them through sorting algorithms. The types keep comparison based on logical keys while making element size/layout more demanding than simple integers.

## Dependencies
Imports `std::cmp::Ordering`. It has no external runtime dependencies.

## Integration Points
Used by sort test modules under `tests/sort` to validate algorithm behavior for ABI-heavy or wide element types.

## Risks
Comparison implementations must remain total for sort tests that expect `Ord`. Large values can make tests expensive if used at high lengths. FFI-like layout changes can alter what movement patterns are covered.

## Test/Build Signals
Signals come from downstream sort tests that instantiate these types. Build success confirms trait implementations satisfy `Ord` bounds.

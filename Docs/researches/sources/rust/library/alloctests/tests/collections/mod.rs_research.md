# Research: sources/rust/library/alloctests/tests/collections/mod.rs

## Purpose
Declares the collection test submodules included in this subset: binary heap behavior and cross-collection equality length short-circuit checks.

## Important APIs/Data Structures
The only items are `mod binary_heap;` and `mod eq_diff_len;`.

## Control Flow
There is no runtime logic. Compilation of this module recursively compiles and runs tests from its two child modules.

## Dependencies
Depends on sibling files `binary_heap.rs` and `eq_diff_len.rs`.

## Integration Points
Included by `tests/lib.rs` as `mod collections`, providing a namespace for collection-specific tests.

## Risks
Adding or removing child modules changes which tests run. A file rename without updating this module breaks compilation.

## Test/Build Signals
Build success confirms module wiring. Test signals come from the child modules.

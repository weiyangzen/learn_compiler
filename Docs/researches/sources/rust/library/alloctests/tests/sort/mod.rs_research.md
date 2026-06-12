# Research: sources/rust/library/alloctests/tests/sort/mod.rs

## Purpose
Defines the sort-test abstraction and wires the sort submodules. It is the namespace root for stable, unstable, partial, pattern, FFI, and distribution-based sort tests.

## Important APIs/Data Structures
The `Sort` trait requires `name`, `sort<T: Ord>`, and `sort_by<T, F>`. Module declarations include `ffi_types`, `known_good_stable_sort`, `partial`, `patterns`, `tests`, and `zipf`.

## Control Flow
Concrete sort test implementations implement `Sort`, then child test modules can run common correctness cases against them. Compilation of this module loads the listed child modules.

## Dependencies
Depends on `String` from the prelude/alloc and `std::cmp::Ordering` in trait bounds. It also depends on the declared child modules.

## Integration Points
Provides the shared contract used by the sort test suite. The listed files in this work item use it directly or indirectly for pattern generation and partial sorting.

## Risks
Trait signature changes require updates across all sort test implementations. Module declarations include child files outside this work item, so this file is a central wiring point for more than the listed subset.

## Test/Build Signals
Build success validates module wiring and trait conformance. Runtime sort signals come from child modules.

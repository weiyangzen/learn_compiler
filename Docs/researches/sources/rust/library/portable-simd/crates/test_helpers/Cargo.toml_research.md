# Research: sources/rust/library/portable-simd/crates/test_helpers/Cargo.toml

## Purpose
Defines the unpublished `test_helpers` crate used by portable-simd property tests.

## Important APIs/Data Structures
Declares package `test_helpers` version `0.1.0`, edition 2021, `publish = false`, and dependencies on workspace `proptest` with `alloc` and `std` features plus `float-cmp = "0.10"`.

## Control Flow
Cargo consumes this manifest to build helper strategies, equality wrappers, and lane-expansion macros used by the test suite.

## Dependencies
Depends on workspace proptest and the external float comparison crate. It is used only in tests, not as a published library.

## Integration Points
Backs most `core_simd` and `std_float` tests in this subset with strategies, comparison assertions, and target accommodations.

## Risks
Version or feature drift in proptest can alter generated cases or wasm availability. Since the crate is unpublished and path-based, workspace layout changes can break test builds.

## Test/Build Signals
Successful compilation of portable-simd tests confirms this manifest resolves. Dependency resolution failures block test execution early.

# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-769-bad-instantiation-test.rs

## Purpose
checks template instantiation layout tests for a generic rooted value.

## Important APIs/Data Structures
module `root`, generic struct `Rooted<T>`, alias `AutoValueVector_Alias`, and specialization layout checks.

## Control Flow
`Rooted<T>::default` zero-initializes storage; specialization checks compile at const time.

## Dependencies
depends on `UnsafeCell<T>` phantom data, `MaybeUninit`, and C int aliasing.

## Integration Points
integrates bindgen's template specialization tests with Rust generic structs.

## Risks
risk is bad template instantiation, wrong phantom marker, or invalid layout expectation for aliases.

## Test/Build Signals
const layout checks for `Rooted<c_int>` and `Rooted<AutoValueVector_Alias>` are the signals.

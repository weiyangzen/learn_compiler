# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/bitfield-enum-basic.rs

## Purpose
This snapshot verifies bitfield-style enum generation using transparent newtypes and bitwise operator implementations.

## Important APIs/data structures
`Foo` wraps `c_int`, `Buz` wraps `c_schar`, `_bindgen_ty_1` wraps `c_uint`, and `Dummy__bindgen_ty_1` wraps `c_uint`. Each flag type has constants and implementations of `BitOr`, `BitOrAssign`, `BitAnd`, and `BitAndAssign`. `Dummy` is a one-byte addressable struct with associated enum constants.

## Control flow
Operator implementations construct new wrapper values from primitive bitwise operations. There is no complex branching.

## Dependencies
The file uses `std::ops` bit traits and raw C integer types.

## Integration points
It is a golden output for C/C++ enum flags represented as Rust transparent newtypes.

## Risks
Underlying signedness matters: `Buz` uses `c_schar`, while other flag sets use wider integer types. Incorrect repr or operator output type would alter flag semantics.

## Test/build signals
Compilation validates all operator impls and constants. Layout assertions validate `Dummy` size/alignment 1.

# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/bitfield-enum-repr-transparent.rs

## Purpose
This snapshot verifies enum flag generation with explicit transparent representation.

## Important APIs/data structures
`Foo` is emitted as `#[repr(transparent)] pub struct Foo(pub c_int)` with constants and bitwise operator implementations for `BitOr`, `BitOrAssign`, `BitAnd`, and `BitAndAssign`.

## Control flow
Operator methods directly combine wrapped integer values and return or update `Foo`.

## Dependencies
The file uses `std::ops` bit traits and `std::os::raw::c_int`.

## Integration points
It is a golden output for bindgen's transparent enum flag representation.

## Risks
Transparent newtype ABI depends on exactly one non-zero-sized field. Changing the wrapper field type or repr would affect FFI compatibility and trait behavior.

## Test/build signals
Successful compilation validates operator impls and wrapper construction. Snapshot comparison confirms `repr(transparent)`, derives, constants, and impl shapes.

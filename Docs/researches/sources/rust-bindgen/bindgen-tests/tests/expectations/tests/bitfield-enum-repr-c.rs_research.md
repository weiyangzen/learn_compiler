# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/bitfield-enum-repr-c.rs

## Purpose
This snapshot verifies enum flag generation when the requested representation is C-compatible rather than the default transparent wrapper style.

## Important APIs/data structures
The file defines flag type `Foo` with constants and bitwise operator implementations. It uses a `#[repr(C)]`-oriented representation while preserving wrapper-style bit operations.

## Control flow
The bitwise trait implementations are direct arithmetic wrappers: they combine the underlying integer values and return a new flag value.

## Dependencies
The code depends on `std::ops::{BitOr, BitOrAssign, BitAnd, BitAndAssign}` and raw C integer storage.

## Integration points
It is a golden output for bindgen's enum representation options, especially flag-like enums.

## Risks
The exact repr controls ABI compatibility. Confusing `repr(C)` with `repr(transparent)` would change the expected snapshot and possibly consumer assumptions.

## Test/build signals
Compilation validates all operator impls and constants. Snapshot comparison verifies the emitted repr attribute and derives.

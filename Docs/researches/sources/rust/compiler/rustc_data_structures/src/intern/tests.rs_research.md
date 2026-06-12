# Research: sources/rust/compiler/rustc_data_structures/src/intern/tests.rs

## Purpose
The tests document and verify the semantic contract of `Interned`: equality is pointer identity, while ordering delegates to the underlying value only when pointers differ.

## Important APIs/Data Structures
The local `S(u32)` type implements `PartialEq` by panicking, and its ordering implementations assert they are never asked to compare equal values. Tests construct several `Interned::new_unchecked` wrappers around stack values.

## Control Flow
`test_uniq` compares wrappers around distinct values, duplicate wrappers around the same value, and a uniqueness-violating same-content/different-address value. It then checks `cmp` and `partial_cmp` for less-than, greater-than, and pointer-equal cases.

## Dependencies
The tests import `super::*` to use `Interned`, `Ordering`, and trait implementations from `intern.rs`.

## Integration Points
This is a focused unit signal for all compiler interners that rely on `Interned` wrappers. It clarifies that consumers must not expect value equality unless canonicalization is enforced externally.

## Risks
The test intentionally demonstrates a contract violation, but only for equality behavior. It does not cover hashing or stable hashing directly.

## Test/Build Signals
Passing tests show that `Interned::eq` never calls `S::eq`, and pointer-equal ordering returns `Equal` without invoking `S::cmp`/`partial_cmp`.

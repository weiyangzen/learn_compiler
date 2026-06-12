# Research: sources/rust/library/std/tests/volatile-fat-ptr.rs

## Purpose
This small test verifies volatile read/write support for fat pointers by using a `&'static str`, whose pointer representation includes data pointer and length metadata.

## Important APIs/Data Structures
- `std::ptr::read_volatile` and `write_volatile` are the APIs under test.
- The tested value is `&'static str`, a fat pointer to string slice data.

## Control Flow
The test initializes a mutable `&'static str`, performs an unsafe volatile read and checks the value, then performs an unsafe volatile write to replace it and verifies the updated binding.

## Dependencies
Only `std::ptr::{read_volatile, write_volatile}` is imported. The unsafe block is local and directly surrounds the volatile operations.

## Integration Points
This test integrates with compiler codegen and standard pointer APIs for dynamically sized pointee metadata. It helps catch regressions where volatile operations mishandle wide pointers.

## Risks
The test validates semantic round-tripping but not generated assembly. It assumes the string literals remain valid for `'static`, which is guaranteed.

## Test/Build Signals
The single `#[test]` passes when volatile operations preserve and update fat-pointer metadata correctly.

# Research: sources/rust-clippy/tests/ui/zero_offset.rs

## Purpose
Checks warnings for offsetting, adding, or subtracting zero on pointers to zero-sized types.

## Important APIs/Data Structures
Primary lint: `clippy::zst_offset`. Uses raw pointer methods `offset`, `wrapping_add`, `sub`, `wrapping_sub`, and `core::ptr::NonNull` methods.

## Control Flow
Operations on `*mut ()`, `*const ()`, and `NonNull<()>` trigger; equivalent operations on `i32` pointers are controls.

## Dependencies
Depends on unsafe pointer APIs and type-size classification.

## Integration Points
Validates lint coverage for raw pointer and `NonNull` pointer arithmetic.

## Risks
Must avoid flagging sized pointees and respect existing pointer offset lints.

## Test/Build Signals
UI annotations expect `zst_offset` diagnostics.

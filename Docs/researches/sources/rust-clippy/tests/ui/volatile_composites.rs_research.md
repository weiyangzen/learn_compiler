# Research: sources/rust-clippy/tests/ui/volatile_composites.rs

## Purpose
Checks warnings for volatile reads/writes of composite or layout-sensitive types, while allowing scalar registers, ZSTs, transparent scalar wrappers, pointers, repr integer enums, and SIMD.

## Important APIs/Data Structures
Primary lint: `clippy::volatile_composites`. Uses raw pointer `read_volatile` and `write_volatile`, `std::ptr` and `core::ptr` functions, `std::ptr::NonNull`, transparent wrapper types, wide pointers, enums, SIMD, and generic helper `do_device_write`.

## Control Flow
`main` performs volatile operations on individual fields as controls, then whole structs, wide pointers, plain enums, sum types, and `String` as diagnostics. Additional blocks document allowed cases.

## Dependencies
Requires `ptr_metadata` and `portable_simd` features plus unsafe pointer APIs.

## Integration Points
Exercises type layout classification for memory-mapped I/O patterns and span resolution for inherent and free volatile functions.

## Risks
False positives can block legitimate register access; false negatives can encourage unsound volatile access to composite Rust layouts.

## Test/Build Signals
UI diagnostics are expected for composite volatile operations marked with `//~`.

# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/libclang-9/ptr32-has-different-size.rs

## Purpose

This libclang 9 expectation validates pointer-size-sensitive output for a 32-bit target condition. It checks that a test struct containing a raw pointer has the expected 4-byte pointer-driven layout.

## Important APIs and Data Structures

Structs include `TEST_STRUCT`. Type aliases include `TEST`. Representation attributes observed: `C`. Derive sets include `Debug, Copy, Clone`.  There are 1 explicit `Default` implementations, generally using zeroed `MaybeUninit` for C-compatible initialization.

## Control Flow

Control flow is limited to generated constructors and default implementations. These zero-initialize C-compatible records and otherwise leave behavior to consumers that fill fields before FFI use.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. C scalar and void types are taken from `std::os::raw`. Zero-initializing defaults depend on `std::mem::MaybeUninit` and `ptr::write_bytes`. Compile-time ABI checks depend on `std::mem::offset_of!`, `size_of`, and `align_of`.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. ABI integration is checked by 1 size, 1 alignment, and 1 offset assertion expression(s).

## Risks

Any upstream C layout, target ABI, or Rust representation change can trip the compile-time layout assertions. Zeroed defaults may be invalid for some semantic C++ objects even when they are useful for ABI snapshots.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. The const assertion block must type-check, proving expected size, alignment, and field offsets for the configured target. Because this is version-specific output, libclang version selection is part of the expected build signal.

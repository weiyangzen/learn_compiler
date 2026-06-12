# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/no_size_t_is_usize.rs

## Purpose

This expectation validates configuration where `size_t` is not mapped to Rust `usize`. It emits explicit C integer aliases and a struct using them.

## Important APIs and Data Structures

Structs include `A`. Type aliases include `size_t`, `ssize_t`. Representation attributes observed: `C`. Derive sets include `Debug, Copy, Clone`.  There are 1 explicit `Default` implementations, generally using zeroed `MaybeUninit` for C-compatible initialization.

## Control Flow

Control flow is limited to generated constructors and default implementations. These zero-initialize C-compatible records and otherwise leave behavior to consumers that fill fields before FFI use.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. C scalar and void types are taken from `std::os::raw`. Zero-initializing defaults depend on `std::mem::MaybeUninit` and `ptr::write_bytes`. Compile-time ABI checks depend on `std::mem::offset_of!`, `size_of`, and `align_of`.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. ABI integration is checked by 1 size, 1 alignment, and 3 offset assertion expression(s).

## Risks

Any upstream C layout, target ABI, or Rust representation change can trip the compile-time layout assertions. Zeroed defaults may be invalid for some semantic C++ objects even when they are useful for ABI snapshots.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. The const assertion block must type-check, proving expected size, alignment, and field offsets for the configured target. Trait-derive presence or absence is itself a test signal for bindgen option handling.

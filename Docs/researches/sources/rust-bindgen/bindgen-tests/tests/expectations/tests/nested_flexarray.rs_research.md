# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/nested_flexarray.rs

## Purpose

This expectation validates flexible array members nested behind accessor helpers. It checks generated `layout`, `fixed`, and `fixed_mut` methods for normal and packed representations.

## Important APIs and Data Structures

Structs include `Field`, `Name`, `NamePacked`. Extern functions include `layout`, `fixed`, `fixed_mut`, `flex_ref`, `flex_ref_mut`, `flex_ptr`, `flex_ptr_mut`. Representation attributes observed: `C`, `C, packed`. Derive sets include `Debug, Default`.  There are 1 explicit `Default` implementations, generally using zeroed `MaybeUninit` for C-compatible initialization.

## Control Flow

Runtime behavior is local to generated helper methods and compile-time layout checks; no `extern "C"` block is emitted in this snapshot. Unsafe helper methods operate on raw pointers or packed storage but do not call foreign code.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. C scalar and void types are taken from `std::os::raw`. Zero-initializing defaults depend on `std::mem::MaybeUninit` and `ptr::write_bytes`. Compile-time ABI checks depend on `std::mem::offset_of!`, `size_of`, and `align_of`.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. ABI integration is checked by 3 size, 3 alignment, and 6 offset assertion expression(s).

## Risks

Any upstream C layout, target ABI, or Rust representation change can trip the compile-time layout assertions. Packed structs make references to fields risky; consumers must avoid creating unaligned Rust references. Zeroed defaults may be invalid for some semantic C++ objects even when they are useful for ABI snapshots.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. The const assertion block must type-check, proving expected size, alignment, and field offsets for the configured target.

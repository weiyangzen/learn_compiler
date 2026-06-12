# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/nested-class-field.rs

## Purpose

This expectation validates generation for a class containing a nested class field. It checks both outer and nested struct layouts and the offset of the nested member.

## Important APIs and Data Structures

Structs include `A`, `A_I`. Representation attributes observed: `C`. Derive sets include `Debug, Default, Copy, Clone`.  

## Control Flow

The file is declarative: constants, type aliases, structs, modules, and layout assertion blocks are evaluated at compile time rather than driving runtime behavior.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. C scalar and void types are taken from `std::os::raw`. Compile-time ABI checks depend on `std::mem::offset_of!`, `size_of`, and `align_of`.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. ABI integration is checked by 2 size, 2 alignment, and 1 offset assertion expression(s).

## Risks

Any upstream C layout, target ABI, or Rust representation change can trip the compile-time layout assertions.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. The const assertion block must type-check, proving expected size, alignment, and field offsets for the configured target.

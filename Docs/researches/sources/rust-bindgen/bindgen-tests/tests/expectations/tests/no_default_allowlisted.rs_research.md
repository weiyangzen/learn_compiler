# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/no_default_allowlisted.rs

## Purpose

This expectation validates `Default` suppression on an allowlisted concrete type. It keeps layout assertions and copy/debug traits while omitting default construction.

## Important APIs and Data Structures

Structs include `NoDefault`. Representation attributes observed: `C`. Derive sets include `Debug, Copy, Clone`.  

## Control Flow

The file is declarative: constants, type aliases, structs, modules, and layout assertion blocks are evaluated at compile time rather than driving runtime behavior.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. C scalar and void types are taken from `std::os::raw`. Compile-time ABI checks depend on `std::mem::offset_of!`, `size_of`, and `align_of`.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. ABI integration is checked by 1 size, 1 alignment, and 1 offset assertion expression(s).

## Risks

Any upstream C layout, target ABI, or Rust representation change can trip the compile-time layout assertions.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. The const assertion block must type-check, proving expected size, alignment, and field offsets for the configured target. Trait-derive presence or absence is itself a test signal for bindgen option handling.

# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/non-type-params.rs

## Purpose

This expectation validates C++ non-type template parameters lowered into concrete Rust array wrappers. It checks opaque arrays and a struct that uses fixed instantiations.

## Important APIs and Data Structures

Structs include `__BindgenOpaqueArray`, `UsesArray`. Type aliases include `Array16`, `ArrayInt4`. Representation attributes observed: `C`. Derive sets include `PartialEq, Eq, Copy, Clone, Debug, Hash`, `Debug, Default, Copy, Clone`.  

## Control Flow

The file is declarative: constants, type aliases, structs, modules, and layout assertion blocks are evaluated at compile time rather than driving runtime behavior.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. Compile-time ABI checks depend on `std::mem::offset_of!`, `size_of`, and `align_of`.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. ABI integration is checked by 1 size, 1 alignment, and 3 offset assertion expression(s).

## Risks

Any upstream C layout, target ABI, or Rust representation change can trip the compile-time layout assertions.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. The const assertion block must type-check, proving expected size, alignment, and field offsets for the configured target.

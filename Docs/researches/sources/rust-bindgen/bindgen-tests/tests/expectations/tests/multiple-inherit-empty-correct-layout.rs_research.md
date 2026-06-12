# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/multiple-inherit-empty-correct-layout.rs

## Purpose

This expectation validates layout for multiple inheritance from empty C++ bases. It confirms bindgen represents empty bases in a way that preserves derived class size and offsets.

## Important APIs and Data Structures

Structs include `Foo`, `Bar`, `Baz`. Representation attributes observed: `C`. Derive sets include `Debug, Default, Copy, Clone`.  

## Control Flow

The file is declarative: constants, type aliases, structs, modules, and layout assertion blocks are evaluated at compile time rather than driving runtime behavior.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. ABI integration is checked by 3 size, 3 alignment, and 0 offset assertion expression(s).

## Risks

Any upstream C layout, target ABI, or Rust representation change can trip the compile-time layout assertions.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. The const assertion block must type-check, proving expected size, alignment, and field offsets for the configured target.

# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/libclang-9/macro_fallback_non_system_dir.rs

## Purpose

This libclang 9 expectation validates fallback macro constant parsing from a non-system directory. The generated result is a negative integer constant and no other binding surface.

## Important APIs and Data Structures

Constants include `NEGATIVE`. No representation attributes are emitted. No derive sets are emitted.  

## Control Flow

The file is declarative: constants, type aliases, structs, modules, and layout assertion blocks are evaluated at compile time rather than driving runtime behavior.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot.

## Risks

The main risk is accidental emission drift: adding or removing even an empty binding changes what this regression expects.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. Because this is version-specific output, libclang version selection is part of the expected build signal. Constant values and literal types are the core regression signal for macro parsing.

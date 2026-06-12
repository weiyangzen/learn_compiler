# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-410.rs

## Purpose
records constructor wrapper generation for a C++ type taking a nested namespace argument.

## Important APIs/Data Structures
`root::mozilla::detail::GuardObjectNotifier`, `root::JSAutoCompartment`, extern constructor, and `JSAutoCompartment::new`.

## Control Flow
`new` allocates `MaybeUninit`, calls the extern constructor into it, then assumes initialization.

## Dependencies
depends on `std::mem::MaybeUninit` and the linked C++ constructor symbol.

## Integration Points
integrates C++ constructors as Rust associated unsafe constructors while preserving namespace paths.

## Risks
risk lies in constructor ABI, value-vs-reference parameter lowering, and `assume_init` after a failed or mismatched extern call.

## Test/Build Signals
layout assertions for both placeholder structs and type checking of constructor wrapper are the signals.

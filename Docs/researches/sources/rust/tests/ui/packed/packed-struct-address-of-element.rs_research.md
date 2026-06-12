# Research: sources/rust/tests/ui/packed/packed-struct-address-of-element.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.

## Important APIs/Data Structures
- Functions: `main`.
- Structs: `Foo1`, `Foo2`, `Foo4C`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Unsafe blocks intentionally reach raw pointer, transmute, custom MIR, or packed-field behavior that safe Rust would reject or avoid.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points


## Risks
- The source intentionally uses unsafe or synthetic constructs; it should not be generalized as ordinary safe-code guidance.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Target or environment filters constrain where this test is meaningful: `//@ ignore-emscripten weird assertion?`.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.

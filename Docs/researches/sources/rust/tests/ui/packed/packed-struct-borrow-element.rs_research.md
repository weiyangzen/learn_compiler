# Research: sources/rust/tests/ui/packed/packed-struct-borrow-element.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`.
- Structs: `Foo1`, `Foo2`, `Foo4C`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- Target or environment filters constrain where this test is meaningful: `//@ ignore-emscripten weird assertion?`.
- Inline annotations expect diagnostics including `ERROR reference to field of packed struct is unaligned`.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.

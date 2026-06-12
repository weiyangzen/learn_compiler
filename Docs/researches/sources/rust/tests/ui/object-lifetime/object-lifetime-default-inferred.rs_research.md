# Research: sources/rust/tests/ui/object-lifetime/object-lifetime-default-inferred.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Test that even with prior inferred parameters, object lifetimes of objects after are still Inside a function body, we can just infer both lifetimes, to allow &'tmp (Display+'static).

## Important APIs/Data Structures
- Functions: `foo`, `a`, `b`, `main`.
- Structs: `Foo`, `SomeStruct`.
- Traits: `Test`.
- Impl blocks under test: `impl Test for Foo`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.

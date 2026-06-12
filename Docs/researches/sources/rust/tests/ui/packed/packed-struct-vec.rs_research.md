# Research: sources/rust/tests/ui/packed/packed-struct-vec.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.

## Important APIs/Data Structures
- Functions: `eq`, `fmt`, `main`.
- Structs: `Foo1`, `Foo2`, `Foo4C`.
- Impl blocks under test: `impl PartialEq for Foo1`, `impl fmt::Debug for Foo1`, `impl PartialEq for Foo2`, `impl fmt::Debug for Foo2`, `impl PartialEq for Foo4C`, `impl fmt::Debug for Foo4C`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.

## Dependencies
- Imports include `std::fmt`, `std::mem`.
- Standard/core library touchpoints include `std::mem`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.

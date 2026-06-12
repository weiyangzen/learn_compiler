# Research: sources/rust/tests/ui/overloaded/overloaded-autoderef-order.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Use the first field that you can find. Same for methods, even though there are multiple candidates (at different nesting levels).

## Important APIs/Data Structures
- Functions: `get_x`, `deref`, `new`, `main`.
- Structs: `DerefWrapper`, `DerefWrapperHideX`.
- Type aliases: `Target`.
- Impl blocks under test: `impl DerefWrapper<X, Y>`, `impl Deref for DerefWrapper<X, Y>`, `impl DerefWrapperHideX<X, Y>`, `impl Deref for DerefWrapperHideX<X, Y>`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.

## Dependencies
- Imports include `std::rc::Rc`, `std::ops::Deref`.
- Standard/core library touchpoints include `Rc`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.

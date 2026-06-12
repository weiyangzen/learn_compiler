# Research: sources/rust/tests/ui/overloaded/overloaded-autoderef.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: HACK assert_eq! would panic here because it stores the LHS and RHS in two locals.

## Important APIs/Data Structures
- Functions: `main`.
- Structs: `Point`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- Imports include `std::cell::RefCell`, `std::rc::Rc`.
- Standard/core library touchpoints include `Box`, `Rc`, `String`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.

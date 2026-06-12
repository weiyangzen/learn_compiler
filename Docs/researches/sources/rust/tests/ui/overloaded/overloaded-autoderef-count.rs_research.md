# Research: sources/rust/tests/ui/overloaded/overloaded-autoderef-count.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Check the final state.

## Important APIs/Data Structures
- Functions: `new`, `counts`, `deref`, `deref_mut`, `get`, `main`.
- Structs: `DerefCounter`, `Point`.
- Type aliases: `Target`.
- Impl blocks under test: `impl DerefCounter<T>`, `impl Deref for DerefCounter<T>`, `impl DerefMut for DerefCounter<T>`, `impl Point`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.

## Dependencies
- Imports include `std::cell::Cell`, `std::ops::{Deref, DerefMut}`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.

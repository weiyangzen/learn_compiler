# Research: sources/rust/tests/ui/overloaded/overloaded-calls-param-vtables.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Tests that nested vtables work with overloaded calls.

## Important APIs/Data Structures
- Functions: `main`.
- Structs: `G`.
- Type aliases: `Output`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.

## Dependencies
- Imports include `std::marker::PhantomData`, `std::ops::Add`.
- Unstable features enabled: `unboxed_closures, fn_traits`.
- Standard/core library touchpoints include `std::marker`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.

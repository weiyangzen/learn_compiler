# Research: sources/rust/tests/ui/overloaded/overloaded-index-autoderef.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Test overloaded indexing combined with autoderef. Test explicit IndexMut where `f` must be autoderef: Test explicit Index where `f` must be autoderef:

## Important APIs/Data Structures
- Functions: `index`, `index_mut`, `get`, `get_from_ref`, `inc`, `main`.
- Structs: `Foo`.
- Traits: `Int`.
- Type aliases: `Output`.
- Impl blocks under test: `impl Index<isize> for Foo`, `impl IndexMut<isize> for Foo`, `impl Int for isize`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.

## Dependencies
- Imports include `std::ops::{Index, IndexMut}`.
- Standard/core library touchpoints include `Box`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.

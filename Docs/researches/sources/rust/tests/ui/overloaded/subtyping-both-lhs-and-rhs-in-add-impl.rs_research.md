# Research: sources/rust/tests/ui/overloaded/subtyping-both-lhs-and-rhs-in-add-impl.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Tests that binary operators allow subtyping on both the LHS and RHS, and as such do not introduce unnecessarily strict lifetime constraints. Manual reborrow worked even with invariant trait search.

## Important APIs/Data Structures
- Functions: `add`, `try_to_add`, `main`.
- Structs: `Foo`.
- Type aliases: `Output`.
- Impl blocks under test: `impl Add<&'a Foo> for &'a Foo`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.

## Dependencies
- Imports include `std::ops::Add`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.

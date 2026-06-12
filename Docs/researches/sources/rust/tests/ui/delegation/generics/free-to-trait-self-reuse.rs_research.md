# Research: sources/rust/tests/ui/delegation/generics/free-to-trait-self-reuse.rs

## Purpose
This mixed test validates delegation from trait methods with explicit self receivers to free functions and checks generic argument ordering/error diagnostics.

## Important APIs/Data Structures
`Bound<T>` and `Trait<'a, T, const X>` constrain `Self: Bound<T> + Sized`. `Trait` defines `method`, by-value `method2`, and mutable `method3`. Multiple `reuse` aliases target `<usize as Trait...>` and `Trait::...` forms.

## Control Flow
Compilation rejects `String` and `Struct` cases lacking required trait bounds. `main()` calls valid delegated functions and intentionally supplies too few generic arguments for some aliases before valid corrected calls.

## Dependencies
It uses `fn_delegation`, lifetime/type/const generics, receiver forms, trait bounds, and explicit generic arguments.

## Integration Points
The test exercises self-type reuse, trait-path reuse, receiver adaptation, and generic argument counting diagnostics.

## Risks
The file depends on exact generic parameter flattening order. Any change to delegated function generic ordering will affect multiple annotations.

## Test/Build Signals
Expected signal is compile failure for unsatisfied bounds and selected wrong generic argument counts, while later corrected calls typecheck.

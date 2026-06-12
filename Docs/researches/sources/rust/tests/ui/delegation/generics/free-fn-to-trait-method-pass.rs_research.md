# Research: sources/rust/tests/ui/delegation/generics/free-fn-to-trait-method-pass.rs

## Purpose
This run-pass test verifies that trait methods with generic type and lifetime parameters can be delegated as free functions.

## Important APIs/Data Structures
Module `types` defines `Trait<T>::foo<U>(&self, x: U, y: T) -> (T, U)`. Module `types_and_lifetimes` defines `Trait<'a, T>::foo<'b, U>(&self, _: &'b U, _: &'a T) -> bool`.

## Control Flow
`main()` calls delegated free functions `types` and `types_and_lifetimes`, checking tuple output and boolean result.

## Dependencies
It uses `fn_delegation`, trait generics, method generics, lifetimes, and blanket implementations for `u8`.

## Integration Points
The test validates flattening of trait and method generics into delegated free-function signatures.

## Risks
Generic argument order is central; changing trait parameter order changes explicit call syntax.

## Test/Build Signals
Expected signal is run-pass with `(1, "str")` and `true`.

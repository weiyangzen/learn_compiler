# Research: sources/rust/library/std/tests/eq-multidispatch.rs

## Purpose
This test verifies that `PartialEq` dispatch selects the implementation matching the left-hand-side and right-hand-side types, including asymmetric cross-type equality.

## Important APIs/Data Structures
The file defines `Bar`, `Baz`, `Foo`, and `Fu`. `Baz` implements homogeneous `PartialEq`. `Foo` and `Fu` implement `PartialEq` for each other, while `Foo` and `Bar` implement cross-type comparisons that return false. `Bar` derives `PartialEq`.

## Control Flow
The single test evaluates `Bar != Foo`, `Foo != Bar`, homogeneous equality for `Bar` and `Baz`, and cross-type equality between `Foo` and `Fu` in both directions.

## Dependencies
The file depends only on `PartialEq`, derived `Debug`, and the `assert_eq!`/`assert!` test macros from std/prelude.

## Integration Points
This is a language-library integration test for operator desugaring and trait resolution. It checks that `==` and `!=` choose the appropriate `PartialEq<Rhs>` implementation for the expression direction.

## Risks
A regression in trait selection could incorrectly require symmetric implementations, prefer a derived homogeneous implementation, or use the wrong `Rhs`, changing equality results.

## Test/Build Signals
Success requires all assertions to pass and the mixed-type comparisons to compile. Compile failures would be as meaningful as runtime assertion failures.

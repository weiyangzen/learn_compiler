# Research: sources/rust/tests/ui/delegation/generics/free-to-trait-static-reuse.rs

## Purpose
This mixed test validates delegation from static trait methods to free functions and checks that self type must be specified for ambiguous trait paths.

## Important APIs/Data Structures
`Trait<'a, T, const X>` requires `Self: Bound<T>` and defines static method `static_method<'c, U, const B>(x: usize)`. Valid aliases use `<usize as Trait...>`; invalid aliases use `Trait::...` without a self type or invalid implementors.

## Control Flow
Compilation emits type annotation and missing self-type errors for ambiguous trait paths, plus bound errors for `String` and `Struct`. `main()` calls the valid aliases.

## Dependencies
It uses `fn_delegation`, deduplicated diagnostics, const generics, method generics, and delegation bodies using `self` as an argument expression.

## Integration Points
The test targets static method delegation, explicit self type resolution, and generic parameter flattening.

## Risks
If delegation inference grows more permissive, the `Trait::static_method` error cases may change.

## Test/Build Signals
Expected signal is compile failure for the annotated invalid aliases, with valid aliases typechecking in `main()`.

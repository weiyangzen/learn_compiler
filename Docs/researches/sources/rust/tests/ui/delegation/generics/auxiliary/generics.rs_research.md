# Research: sources/rust/tests/ui/delegation/generics/auxiliary/generics.rs

## Purpose
This auxiliary crate supplies generic free and trait methods for delegation generics tests.

## Important APIs/Data Structures
It exports `foo<'a: 'a, 'b: 'b, T: Clone, U: Clone, const N: usize>()` and trait `Trait<'b, T, const N: usize>` with method `foo<'d: 'd, U, const M: bool>(self)`. `u8` implements `Trait<'static, i32, 1>`.

## Control Flow
The functions are empty and exist for type/signature checking, not runtime behavior.

## Dependencies
It uses generic lifetimes, type parameters, const generics, trait bounds, and `Sized`.

## Integration Points
Downstream tests delegate these items in free, inherent, and trait contexts to verify generic parameter preservation.

## Risks
Changing generic parameter order or bounds would invalidate many downstream assertions.

## Test/Build Signals
Expected signal is successful auxiliary crate compilation and downstream run-pass behavior.

# Research: sources/rust/tests/ui/delegation/generics/inherent-impl-to-trait-method-pass.rs

## Purpose
This run-pass test verifies an inherent impl can delegate a method to a generic trait method using an expression body for the receiver.

## Important APIs/Data Structures
`Trait<T>` defines generic method `foo<U>(&self, x: T, y: U) -> (T, U)`. Unit `()` implements `Trait<T>`. `S<T>(T, ())` delegates `Trait::foo` in its inherent impl using `self.1` as the receiver.

## Control Flow
`main()` constructs `S((), ())` and calls `s.foo(1u32, 2i32)`, expecting the tuple `(1u32, 2i32)`.

## Dependencies
It uses `fn_delegation`, generic trait methods, inherent impl generics, and tuple struct field access.

## Integration Points
The test covers receiver expression adaptation from an inherent type to a trait implementor.

## Risks
Changing the second field type away from `()` would require a matching `Trait<T>` implementation.

## Test/Build Signals
Expected signal is run-pass with the tuple assertion succeeding.

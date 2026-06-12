# Research: sources/rust/tests/ui/delegation/generics/impl-to-free-fn-pass.rs

## Purpose
This run-pass test verifies delegation from impl contexts to generic free functions.

## Important APIs/Data Structures
`to_reuse::foo<T, U>(_: T, y: U) -> U` is reused in both a trait impl for `S<U>` and an inherent impl for `S<T>`. `Trait<T>` defines method `foo(&self, x: T) -> T`.

## Control Flow
`main()` constructs `S(F, 42)`, calls the inherent delegated `S::<i32>::foo(F, 1)`, and calls the trait delegated method through `<S<_> as Trait<_>>::foo`.

## Dependencies
It uses `fn_delegation`, generic impl parameters, and receiver body adaptation.

## Integration Points
The file validates that impl generics are combined with delegated free function generics and trait method signatures.

## Risks
Changing `to_reuse::foo` parameter order would change how the delegation body supplies `&self.0`.

## Test/Build Signals
Expected signal is run-pass with both delegated calls returning `1`.

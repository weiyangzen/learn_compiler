# Research: sources/rust/tests/ui/delegation/generics/impl-to-trait-method.rs

## Purpose
This negative test validates bound propagation and inference errors when impls delegate to trait methods.

## Important APIs/Data Structures
Module `bounds` defines `Trait0`, `Trait1<T>::foo<U>` with bounds requiring `T`, `U`, and `Self` to implement `Trait0`; `S` delegates `Trait1::<T>::foo` to `F`. Module `unconstrained_parameter` defines `Trait<T>::foo` and an inherent delegation with unconstrained `T`.

## Control Flow
Compilation reports missing `Trait0` implementations for `S` and `F`, then reports type annotation needs for the unconstrained delegation.

## Dependencies
It uses `fn_delegation`, generic trait bounds, where clauses, and inference diagnostics.

## Integration Points
The test covers how delegated trait method obligations are evaluated in impl and inherent contexts.

## Risks
Adding `Trait0` impls would remove the intended bound failures. Inference improvements may alter the unconstrained parameter diagnostic.

## Test/Build Signals
Expected signal is compile failure for unsatisfied bounds and type annotations needed.

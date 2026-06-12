# Research: sources/rust/tests/ui/delegation/explicit-paths-pass.rs

## Purpose
This run-pass test validates successful delegation from explicit trait, implementation, free-function, and standard-library paths.

## Important APIs/Data Structures
`Trait` provides instance and static methods. `S(F)` delegates methods from `Trait`, `<F as Trait>`, local free function `to_reuse::foo`, and `<str as Display>::fmt`.

## Control Flow
`main()` constructs `S(F)`, calls delegated instance/static methods, formats `S`, and declares a local `reuse to_reuse::foo` before calling `foo(42)`.

## Dependencies
It uses `fn_delegation`, `std::fmt::Display`, and a local helper module.

## Integration Points
This file tests explicit delegation paths in trait impls, inherent impls, trait impls for std traits, and local item scopes.

## Risks
The static method examples rely on argument rewriting through `{ ... }` bodies; signature changes can invalidate expected values.

## Test/Build Signals
Expected signal is run-pass with assertions for values `42`, `43`, `21`, and formatted `"hello world!"`.

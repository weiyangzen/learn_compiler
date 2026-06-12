# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-833.rs

## Purpose
checks generic nsTArray emission.

## Important APIs/Data Structures
generic struct `nsTArray<T>`.

## Control Flow
declaration-only generic type emission.

## Dependencies
depends on Rust generics.

## Integration Points
integrates C++ template containers with Rust generic structs.

## Risks
risk is dropping the type parameter or emitting an unusable generic field.

## Test/Build Signals
successful compilation of `nsTArray<T>` is the signal.

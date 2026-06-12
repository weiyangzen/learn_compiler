# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-645-cannot-find-type-T-in-this-scope.rs

## Purpose
checks that aliases inside generic structs keep the correct type parameter.

## Important APIs/Data Structures
tuple struct `RefPtr<T>`, generic `HasRefPtr<T>`, and alias `HasRefPtr_TypedefOfT<T>`.

## Control Flow
no runtime control flow.

## Dependencies
depends on Rust generic type parameters.

## Integration Points
integrates C++ typedefs of template parameters into Rust aliases.

## Risks
risk is emitting `T` outside scope or losing the generic parameter on the alias.

## Test/Build Signals
successful compilation of the generic alias is the test signal.

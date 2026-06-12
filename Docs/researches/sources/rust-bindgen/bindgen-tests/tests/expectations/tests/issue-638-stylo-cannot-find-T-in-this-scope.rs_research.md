# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-638-stylo-cannot-find-T-in-this-scope.rs

## Purpose
checks generic alias scope inside a Stylo-style `RefPtr` use.

## Important APIs/Data Structures
generic `RefPtr<T>`, struct `UsesRefPtrWithAliasedTypeParam<U>`, and alias `UsesRefPtrWithAliasedTypeParam_V<U>`.

## Control Flow
no runtime behavior beyond structural type emission.

## Dependencies
depends on Rust generics and `PhantomData`/field types as generated.

## Integration Points
integrates C++ template parameter scoping into Rust generic aliases.

## Risks
risk is emitting an alias that references `T` outside its scope.

## Test/Build Signals
successful compilation of the generic struct and alias is the signal.

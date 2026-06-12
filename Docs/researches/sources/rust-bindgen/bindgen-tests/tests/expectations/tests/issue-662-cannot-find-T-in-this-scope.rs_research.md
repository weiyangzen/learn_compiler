# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-662-cannot-find-T-in-this-scope.rs

## Purpose
validates template parameter propagation through nested pointer-holder types.

## Important APIs/Data Structures
generic `RefPtr<T>`, `nsMainThreadPtrHolder<T>`, and `nsMainThreadPtrHandle<T>`.

## Control Flow
declaration-only flow; generic fields encode the relationships.

## Dependencies
depends on Rust generics and generated pointer/reference-like fields.

## Integration Points
integrates C++ smart-pointer templates into Rust type definitions.

## Risks
risk is references to `T` escaping scope or inconsistent generic parameter naming.

## Test/Build Signals
successful compilation of all generic structs is the signal.

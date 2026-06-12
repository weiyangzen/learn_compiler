# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-662-part-2.rs

## Purpose
covers a second reduced template-scope case using a tuple `RefPtr`.

## Important APIs/Data Structures
`RefPtr<T>`, `nsMainThreadPtrHolder<T>`, and `nsMainThreadPtrHandle<U>`.

## Control Flow
no runtime behavior; type relationships are checked by the compiler.

## Dependencies
depends on Rust generics.

## Integration Points
integrates alternate template parameter names through holder/handle generated types.

## Risks
risk is assuming parameter names must match or emitting an unresolved generic.

## Test/Build Signals
compilation of the holder and handle structs is the build signal.

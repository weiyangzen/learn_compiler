# Research: sources/rust/library/coretests/tests/iter/adapters/copied.rs

## Purpose
This file tests the `Iterator::copied` adapter for references to `Copy` values.

## Important APIs/Data Structures
The key API is `copied`, used with reference iterators and collection into owned values.

## Control Flow
The test creates a sequence of references, applies `copied`, and asserts the resulting values match the original copyable inputs.

## Dependencies
The file depends on `core::iter::*` and `Copy` semantics for primitive values.

## Integration Points
It is loaded by `iter/adapters/mod.rs` and covers the lightweight copy counterpart to `cloned`.

## Risks
The main risks are trait-bound regressions or adapter output type changes that would break common reference-iterator pipelines.

## Test/Build Signals
Passing tests confirm that `copied` compiles and produces owned copy values through the standard iterator path.

# Research: sources/rust/src/tools/rust-analyzer/crates/stdx/src/non_empty_vec.rs

## Purpose
This file provides a minimal vector-like container guaranteed to contain at least one element.

## Important APIs and Data Structures
`NonEmptyVec<T>` stores `first: T` and `rest: Vec<T>`. Methods are `new`, `last_mut`, `pop`, `push`, `len`, and `into_last`.

## Control Flow
The first element is stored outside the backing vector, preserving non-empty invariants. `pop` only removes from `rest`, so it never removes the first element. `into_last` returns the last pushed element or the first if no rest exists.

## Dependencies
It depends only on `Vec` from the standard library.

## Integration Points
Consumers can use it where an API needs stack-like mutation but an empty state is invalid or must be impossible by type.

## Risks
`pop` returning `None` does not mean the structure is empty; it means only the first element remains. There are no iterator or indexing impls, so callers may need additional APIs if usage grows.

## Test/Build Signals
There are no local tests in this file. Build coverage comes from downstream uses; unit tests should cover `pop`, `last_mut`, `len`, and `into_last` semantics if behavior changes.

# Research: sources/rust/library/coretests/tests/iter/adapters/by_ref_sized.rs

## Purpose
This file verifies that `Iterator::by_ref` can be used in contexts requiring a sized iterator reference and that consuming the by-reference view advances the original iterator.

## Important APIs/Data Structures
The key API is `Iterator::by_ref`, used with range iterators and ordinary iterator combinators from `core::iter`.

## Control Flow
The single test creates an iterator, borrows it with `by_ref`, consumes part of the sequence, and then continues using the original iterator to assert that state was shared.

## Dependencies
The file depends on `core::iter::*` and the common iterator trait implementations in core.

## Integration Points
It is included by `iter/adapters/mod.rs` and complements broader by-reference tests in `iter/traits/iterator.rs`.

## Risks
The risk is small but important for ergonomics: changing `by_ref` sizing or borrowing behavior could break chained iteration patterns.

## Test/Build Signals
Passing compilation and runtime assertions signal that `by_ref` remains usable as a sized adapter and preserves iterator state correctly.

# Research: sources/rust/library/coretests/tests/iter/adapters/peekable.rs

## Purpose
This file tests `Iterator::peekable`, including peeking, mutation through `peek_mut`, count/nth/last/fold paths, remembered `None`, `next_if`, `next_if_eq`, non-fused behavior, and panic safety.

## Important APIs/Data Structures
The tests use `peekable`, `peek`, `peek_mut`, `next_if`, `next_if_eq`, `count`, `nth`, `last`, `fold`, `rfold`, `try_fold`, and parent helpers such as `CycleIter`. Panic tests use `catch_unwind`.

## Control Flow
Tests alternate between peeking and consuming to check cached state. Mutation tests modify peeked values before consumption. Non-fused and remembered-`None` tests check whether the adapter respects cached exhaustion state. Panic tests ensure internal state remains safe when closures panic.

## Dependencies
The file depends on `core::iter::*`, `core::cell::Cell`, `std::panic`, and parent adapter helpers.

## Integration Points
It is included by `iter/adapters/mod.rs` and protects stateful lookahead behavior used by parsers and streaming code.

## Risks
Risks include stale peek cache, double polling, incorrect mutation visibility, wrong behavior after `None`, and unsound state after panic in `next_if` mappings.

## Test/Build Signals
Passing tests signal that `peekable` maintains a coherent one-item cache across normal, mutable, fallible, and panic paths.

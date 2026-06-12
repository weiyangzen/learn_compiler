# Research: sources/rust/library/coretests/tests/iter/adapters/map.rs

## Purpose
This file tests selected `Iterator::map` behavior, focusing on fallible folds and double-ended mapping.

## Important APIs/Data Structures
The tests use `map`, `try_fold`, `try_rfold`, `next_back`, and `DoubleEndedIterator`.

## Control Flow
Mapped ranges are consumed through fallible fold closures to verify short-circuiting and accumulated output. Reverse tests map values and consume from the back to ensure order and closure application are correct.

## Dependencies
The file depends on `core::iter::*` and try-trait control flow.

## Integration Points
It is included by `iter/adapters/mod.rs` and covers the foundational transformation adapter that many other adapters compose with.

## Risks
Risks include eager closure execution, duplicated mapping, reversed state errors, and specialized fold paths skipping closure application.

## Test/Build Signals
Passing tests confirm that `map` remains lazy and consistent across forward, reverse, and fallible consumption.

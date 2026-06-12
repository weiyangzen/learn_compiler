# Research: sources/rust/library/coretests/tests/iter/adapters/filter.rs

## Purpose
This file tests `Iterator::filter` for counting, folding, try-folding, double-ended iteration, and `next_chunk` leak behavior.

## Important APIs/Data Structures
The tests exercise `filter`, predicate closures, `count`, `fold`, `try_fold`, `rfold`, `try_rfold`, `next_back`, and unstable `next_chunk`. `Rc` is used to detect leaked values in the chunk failure path.

## Control Flow
Tests run predicates over ranges or collections, verify selected elements, and check that fold variants honor predicate order and short-circuiting. The leak test attempts a chunked extraction and verifies ownership cleanup.

## Dependencies
The file depends on `core::iter::*`, `std::rc::Rc`, and iterator try/next-chunk features.

## Integration Points
It is included by `iter/adapters/mod.rs` and validates one of the core lazy selection adapters.

## Risks
Risks include predicate calls occurring too often or in the wrong direction, leaking buffered items on `next_chunk` errors, and broken double-ended filtering.

## Test/Build Signals
Passing tests indicate `filter` remains lazy, leak-free, and correct across forward and reverse consumption paths.

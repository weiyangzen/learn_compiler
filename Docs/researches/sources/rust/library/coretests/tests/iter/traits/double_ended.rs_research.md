# Research: sources/rust/library/coretests/tests/iter/traits/double_ended.rs

## Purpose
This file tests `DoubleEndedIterator` behavior through `rev`, `nth`, `nth_back`, reverse folds, and reverse-position searches.

## Important APIs/Data Structures
The tests use `rev`, `nth`, `nth_back`, `try_fold`, `try_rfold`, `rposition`, predicate closures, and panic behavior.

## Control Flow
Tests reverse iterators and compare forward/backward nth semantics, fold accumulation, and reverse search results. A panic test verifies `rposition` propagates predicate panics without corrupting iteration.

## Dependencies
The file relies on core iterator traits and the test harness; imports are minimal because prelude and parent context cover standard iterator methods.

## Integration Points
It is included by `iter/traits/mod.rs` and protects the core double-ended trait contract used by many adapters and collections.

## Risks
Risks include front/back index confusion, wrong short-circuiting in reverse folds, incorrect predicate order in `rposition`, and state inconsistency after panic.

## Test/Build Signals
Passing tests confirm reverse iteration methods remain coherent with forward iterator semantics.

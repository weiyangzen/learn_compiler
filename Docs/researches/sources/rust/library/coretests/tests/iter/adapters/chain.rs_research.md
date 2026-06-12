# Research: sources/rust/library/coretests/tests/iter/adapters/chain.rs

## Purpose
This file tests the `Iterator::chain` adapter across forward, backward, random-access-like, fold, and non-fused scenarios. It ensures two iterators are consumed in the correct order with accurate accounting.

## Important APIs/Data Structures
The tests use `chain`, `advance_by`, `advance_back_by`, `nth`, `nth_back`, `last`, `count`, `find`, `size_hint`, `fold`, `try_fold`, `rfold`, and `try_rfold`. A local `CrazyIterator` checks behavior under unusual double-ended iteration.

## Control Flow
Tests build chained slices, arrays, ranges, empty iterators, and custom iterators. They consume from front or back, sometimes crossing the boundary between the first and second iterator, and compare outputs or remaining counts.

## Dependencies
The file depends on `core::iter::*`, `core::num::NonZero`, and parent helpers from `super::*`.

## Integration Points
It is loaded by `iter/adapters/mod.rs` and exercises shared iterator contracts that many adapters compose with.

## Risks
Boundary transitions are the largest risk, especially after partial advancement, reverse consumption, early `try_fold` breaks, or non-fused inner iterators.

## Test/Build Signals
Passing tests signal that `chain` maintains order, size hints, and double-ended semantics under mixed consumption patterns.

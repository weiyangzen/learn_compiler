# Research: sources/rust/library/coretests/tests/iter/adapters/skip.rs

## Purpose
This file tests `Iterator::skip` across forward, double-ended, nth, count, last, fold, try-fold, non-fused, and overflow scenarios.

## Important APIs/Data Structures
The tests use `skip`, `nth`, `nth_back`, `advance_by`, `count`, `last`, `fold`, `try_fold`, `next_back`, `NonZero`, and the parent `Unfuse` helper.

## Control Flow
Tests skip different counts over ranges and slices, consume remaining items through varied methods, and assert results. Custom iterators exercise non-fused behavior and arithmetic near `usize` overflow.

## Dependencies
The file depends on `core::iter::*`, `core::num::NonZero`, and `super::Unfuse`.

## Integration Points
It is included by `iter/adapters/mod.rs` and protects a core positioning adapter used throughout iterator pipelines.

## Risks
Risks include off-by-one after skip consumption, wrong reverse behavior, overflow in skip+nth arithmetic, over-polling after non-fused exhaustion, and incorrect residual counts from `advance_by`.

## Test/Build Signals
Passing tests signal that `skip` remains correct and robust across normal, reverse, folded, and edge arithmetic paths.

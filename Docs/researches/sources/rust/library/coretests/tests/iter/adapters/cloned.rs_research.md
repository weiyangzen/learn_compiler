# Research: sources/rust/library/coretests/tests/iter/adapters/cloned.rs

## Purpose
This file tests the `Iterator::cloned` adapter. It verifies cloning of referenced items, side-effect timing, and fold/try-fold specialization behavior.

## Important APIs/Data Structures
The central API is `cloned`, combined with collection, side-effecting iterators, `fold`, `try_fold`, `rfold`, and `try_rfold`.

## Control Flow
Tests iterate over references, clone values into owned outputs, and compare collected vectors. Side-effect tests ensure cloning happens only for consumed items and in expected order.

## Dependencies
The file depends on `core::iter::*` and clone implementations for test values.

## Integration Points
It is included by `iter/adapters/mod.rs` and validates an adapter commonly composed with slice and reference iterators.

## Risks
Risks include eager cloning, missed cloning in specialized fold paths, wrong reverse-order cloning, and broken short-circuit behavior in try-folds.

## Test/Build Signals
Passing tests indicate `cloned` remains lazy, order-preserving, and consistent across normal and folded iteration.

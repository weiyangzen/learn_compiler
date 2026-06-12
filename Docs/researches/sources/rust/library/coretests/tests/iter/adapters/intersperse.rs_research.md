# Research: sources/rust/library/coretests/tests/iter/adapters/intersperse.rs

## Purpose
This file tests `Iterator::intersperse` and `intersperse_with`, which insert separators between items. It covers basic output, size hints, fold and try-fold specializations, strings, non-clone separators, and non-fused iterators.

## Important APIs/Data Structures
Important APIs are `intersperse`, `intersperse_with`, `size_hint`, `fold`, `try_fold`, collection into `String`, and custom `Iterator` implementations that produce intermittent `None`.

## Control Flow
Tests consume interspersed iterators normally and through folds, checking separator placement and short-circuit behavior. Several custom non-fused counters verify that the adapter does not assume permanent exhaustion too early.

## Dependencies
The file depends on `core::iter::*` and the unstable `iter_intersperse` feature.

## Integration Points
It is included by `iter/adapters/mod.rs` and protects separator insertion behavior for both clone-based and closure-generated separators.

## Risks
Risks include extra leading/trailing separators, wrong size hints, unnecessary cloning, closure calls after exhaustion, and incorrect behavior with non-fused inner iterators.

## Test/Build Signals
Passing tests signal correct separator placement, laziness, fold specialization, and resilience to non-fused iteration patterns.

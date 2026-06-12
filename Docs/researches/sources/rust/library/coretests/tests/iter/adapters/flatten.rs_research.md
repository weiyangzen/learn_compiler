# Research: sources/rust/library/coretests/tests/iter/adapters/flatten.rs

## Purpose
This file tests `Iterator::flatten` over nested iterators and arrays. It covers normal flattening, folds, fallible folds, advancement, non-fused outer and inner iterators, double-ended behavior, trusted-length assertions, counting, `last`, and one-shot iterator cases.

## Important APIs/Data Structures
The tests use `flatten`, `advance_by`, `count`, `last`, `fold`, `try_fold`, `rfold`, `try_rfold`, `DoubleEndedIterator`, `TrustedLen`, and parent helpers such as `CycleIter`.

## Control Flow
Tests build nested vectors, arrays, options, ranges, and custom non-fused iterators. They consume flattened output in forward and reverse directions, sometimes stopping early, then assert emitted values and remaining state.

## Dependencies
The file depends on `core::iter::*`, `core::num::NonZero`, `core::assert_eq`, `super::*`, and unstable trusted-length/advance features.

## Integration Points
It is loaded by `iter/adapters/mod.rs` and protects flattening behavior used by `flat_map` and many nested-iterator pipelines.

## Risks
The hard cases are non-fused iterators, one-shot inner iterators, exact size accounting, drop/advance behavior across empty inner iterators, and preserving sound `TrustedLen`.

## Test/Build Signals
Passing tests indicate robust flattening across nested, empty, one-shot, reverse, and optimized length-aware paths.

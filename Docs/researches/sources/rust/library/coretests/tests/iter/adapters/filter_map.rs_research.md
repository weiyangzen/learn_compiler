# Research: sources/rust/library/coretests/tests/iter/adapters/filter_map.rs

## Purpose
This file tests `Iterator::filter_map`, which combines mapping and filtering through `Option` outputs.

## Important APIs/Data Structures
The central APIs are `filter_map`, `fold`, `try_fold`, `rfold`, `try_rfold`, and double-ended iteration over mapped `Option` values.

## Control Flow
Tests transform input sequences with closures returning `Some` or `None`, then verify collected outputs and folded accumulations. Reverse tests ensure `next_back` and reverse folds produce expected ordering.

## Dependencies
The file depends on `core::iter::*` and try-trait control flow for fallible folds.

## Integration Points
It is loaded by `iter/adapters/mod.rs` and protects a frequently composed adapter used for parsing and selective transformation pipelines.

## Risks
Key risks are evaluating closures more than once, keeping `None` entries, reversing order incorrectly, or failing to preserve short-circuit state in try-folds.

## Test/Build Signals
Passing tests confirm that `filter_map` remains lazy, order-preserving, and consistent between direct and fold-based iteration.

# Research: sources/rust/library/coretests/tests/cmp.rs

## Purpose

Tests comparison traits and helpers, including total ordering for primitives, min/max variants, ordering combinators, user-defined equality, defaults, and const comparison.

## Important APIs and Data Structures

Important APIs are `core::cmp`, `Ordering::{Less, Equal, Greater}`, `Ord::min/max/clamp`, `cmp::min/max`, `min_by`, `max_by`, `Ordering::reverse`, `then`, `then_with`, and nested `const_cmp` tests.

## Control Flow

Tests assert ordering results, compare argument order for min/max callbacks, validate ordering combinator semantics, check structural equality behavior, compare default implementations, and compile/run const comparison helpers.

## Dependencies

Depends on `core::cmp` and `core::cmp::Ordering`.

## Integration Points

Part of coretests for comparison semantics used by generic algorithms.

## Risks

Callback argument-order tests are sensitive to API contract details. Const comparison tests must remain within const-evaluable operations.

## Test and Build Signals

Test signal is passing comparison helper tests and nested const comparison checks.

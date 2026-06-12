# Research: sources/rust/tests/ui/binop/binop-evaluation-order-primitive.rs

## Purpose

`sources/rust/tests/ui/binop/binop-evaluation-order-primitive.rs` is a run-pass regression for binary/unary operator typing, overloading, evaluation order, and diagnostics, centered on binop evaluation order primitive. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `main`, `Box::new`, `assert_eq`, `drop`. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away operator trait resolution or coercion changes can affect the expected type errors

## Test/build signals

compiletest directives: `run-pass`; runtime assertions are present.

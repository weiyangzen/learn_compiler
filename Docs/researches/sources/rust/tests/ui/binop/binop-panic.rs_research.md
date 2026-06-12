# Research: sources/rust/tests/ui/binop/binop-panic.rs

## Purpose

`sources/rust/tests/ui/binop/binop-panic.rs` is a compiler UI regression for binary/unary operator typing, overloading, evaluation order, and diagnostics, centered on binop panic. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `my_err`, `main`.

## Control flow

The test is organized around entry through `main`, subprocess execution, panic path. Representative calls or macros include `my_err`, `println`, `panic`, `main`, `to_string`. Successful compilation or the emitted diagnostics provide the result.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

platform and harness directives are part of the test contract panic formatting and symbol names are target- and debug-info-sensitive operator trait resolution or coercion changes can affect the expected type errors

## Test/build signals

compiletest directives: `needs-subprocess`.

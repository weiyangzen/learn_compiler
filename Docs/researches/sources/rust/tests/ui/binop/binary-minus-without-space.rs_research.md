# Research: sources/rust/tests/ui/binop/binary-minus-without-space.rs

## Purpose

`sources/rust/tests/ui/binop/binary-minus-without-space.rs` is a run-pass regression for binary/unary operator typing, overloading, evaluation order, and diagnostics, centered on binary minus without space. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`.

## Control flow

The test is organized around entry through `main`, panic path, match arm selection. Representative calls or macros include `main`, `panic`, `assert_eq`. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- language-reference anchors: `expr.arith-logic.syntax`, `patterns.literal.syntax`, `patterns.literal.intro`.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away panic formatting and symbol names are target- and debug-info-sensitive operator trait resolution or coercion changes can affect the expected type errors

## Test/build signals

compiletest directives: `run-pass`; runtime assertions are present.

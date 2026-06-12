# Research: sources/rust/tests/ui/binding/underscore-prefixed-function-argument.rs

## Purpose

`sources/rust/tests/ui/binding/underscore-prefixed-function-argument.rs` is a run-pass regression for pattern binding, match typing, destructuring, guards, and name resolution, centered on underscore prefixed function argument. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `good`, `called`, `main`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `good`, `FnOnce`, `main`, `called`. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away pattern usefulness and binding-mode changes can silently change the scenario

## Test/build signals

compiletest directives: `run-pass`.

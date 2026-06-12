# Research: sources/rust/tests/ui/binding/ref-in-let-lhs-in-field.rs

## Purpose

`sources/rust/tests/ui/binding/ref-in-let-lhs-in-field.rs` is a compile-pass regression for pattern binding, match typing, destructuring, guards, and name resolution, centered on ref in let lhs in field. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `each`, `main`.
- enums: `PureCounter`.
- attributes/features: `allow(dead_code)`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `allow`, `PureCounterVariant`, `FnOnce`, `PureCounter::PureCounterVariant`, `blk`, `main`. Successful compilation or the emitted diagnostics provide the result.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

pattern usefulness and binding-mode changes can silently change the scenario

## Test/build signals

compiletest directives: `build-pass`.

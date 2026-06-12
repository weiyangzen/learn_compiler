# Research: sources/rust/tests/ui/binding/match-implicit-copy-unique.rs

## Purpose

`sources/rust/tests/ui/binding/match-implicit-copy-unique.rs` is a run-pass regression for pattern binding, match typing, destructuring, guards, and name resolution, centered on match implicit copy unique. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`.
- structs: `Pair`.
- attributes/features: `allow(non_shorthand_field_patterns)`.

## Control flow

The test is organized around entry through `main`, match arm selection, auto-deref or overloaded deref adjustment. Representative calls or macros include `allow`, `main`, `Box::new`, `assert_eq`. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away pattern usefulness and binding-mode changes can silently change the scenario

## Test/build signals

compiletest directives: `run-pass`; runtime assertions are present.

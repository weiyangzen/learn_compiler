# Research: sources/rust/tests/ui/autoref-autoderef/autoderef-method-twice-but-not-thrice.rs

## Purpose

`sources/rust/tests/ui/autoref-autoderef/autoderef-method-twice-but-not-thrice.rs` is a run-pass regression for method receiver adjustment, auto-borrow, and deref candidate search, centered on autoderef method twice but not thrice. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `double`, `main`.
- traits: `double`.
- impls: `double for Box<usize>`.
- attributes/features: `allow(non_camel_case_types)`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `allow`, `double`, `main`, `Box::new`, `assert_eq`. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away

## Test/build signals

compiletest directives: `run-pass`; runtime assertions are present.

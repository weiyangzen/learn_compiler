# Research: sources/rust/tests/ui/borrowck/alias-liveness/rpit-static.rs

## Purpose

`sources/rust/tests/ui/borrowck/alias-liveness/rpit-static.rs` is a compile-pass regression for borrow-check liveness for aliases, opaque types, and higher-ranked lifetimes, centered on rpit static. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `foo`, `overlapping_mut`, `live_past_borrow`, `main`.
- traits: `Captures`.
- impls: `Captures<`, `Sized`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `foo`, `overlapping_mut`, `live_past_borrow`, `main`. Successful compilation or the emitted diagnostics provide the result.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

compiletest directives: `check-pass`.

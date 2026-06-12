# Research: sources/rust/tests/ui/borrowck/alias-liveness/higher-ranked-outlives-for-capture.rs

## Purpose

`sources/rust/tests/ui/borrowck/alias-liveness/higher-ranked-outlives-for-capture.rs` is a compiler UI regression for borrow-check liveness for aliases, opaque types, and higher-ranked lifetimes, centered on higher ranked outlives for capture. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `test`, `statik`, `main`.
- traits: `Captures`, `Outlives`.
- impls: `Captures<`, `Outlives<`, `Sized`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `statik`, `test`, `vec`, `main`. Successful compilation or the emitted diagnostics provide the result.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

the build result itself is the primary signal.

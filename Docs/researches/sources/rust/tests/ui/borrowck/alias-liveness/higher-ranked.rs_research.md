# Research: sources/rust/tests/ui/borrowck/alias-liveness/higher-ranked.rs

## Purpose

`sources/rust/tests/ui/borrowck/alias-liveness/higher-ranked.rs` is a compile-pass regression for borrow-check liveness for aliases, opaque types, and higher-ranked lifetimes, centered on higher ranked. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `test`, `opaque_doesnt_use_temporary`, `main`.
- traits: `Captures`, `Outlives`.
- impls: `Captures<`, `Outlives<`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `opaque_doesnt_use_temporary`, `test`, `vec`, `main`. Successful compilation or the emitted diagnostics provide the result.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

compiletest directives: `check-pass`.

# Research: sources/rust/tests/ui/borrowck/alias-liveness/opaque-type-param.rs

## Purpose

`sources/rust/tests/ui/borrowck/alias-liveness/opaque-type-param.rs` is a compiler UI regression for borrow-check liveness for aliases, opaque types, and higher-ranked lifetimes, centered on opaque type param. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `foo`, `bar`, `main`.
- traits: `Trait`.
- impls: `Trait`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `bar`, `main`. Successful compilation or the emitted diagnostics provide the result.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

the build result itself is the primary signal.

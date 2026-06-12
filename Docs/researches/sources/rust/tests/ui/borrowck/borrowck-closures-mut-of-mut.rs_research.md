# Research: sources/rust/tests/ui/borrowck/borrowck-closures-mut-of-mut.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-closures-mut-of-mut.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck closures mut of mut. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `get`, `set`, `a`, `main`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `get`, `set`, `a`, `c2`, `c1`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

compiletest directives: `edition:2015..2021`; inline expectations: ^ ERROR two closures require unique access to `x` at the same time.

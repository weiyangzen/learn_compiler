# Research: sources/rust/tests/ui/borrowck/borrowck-closures-unique.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-closures-unique.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck closures unique. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `get`, `set`, `a`, `b`, `c`, `d`, `e`, `f`, `main`.
- constants/statics: `mut`.

## Control flow

The test is organized around entry through `main`, panic path. Representative calls or macros include `borrowed`, `get`, `set`, `a`, `c1`, `c2`, `b`, `c`, `d`, `e`, and 3 more. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift panic formatting and symbol names are target- and debug-info-sensitive borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

compiletest directives: `edition:2015..2021`; inline expectations: ERROR closure requires unique access to `x`, ERROR two closures require unique access to `x` at the same time, ^ ERROR cannot assign to `x`, as it is not declared as mutable.

# Research: sources/rust/tests/ui/borrowck/borrowck-loan-rcvr.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-loan-rcvr.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck loan rcvr. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `impurem`, `blockm`, `a`, `b`, `main`.
- structs: `Point`.
- traits: `Methods`.
- impls: `Methods for Point`.

## Control flow

The test is organized around entry through `main`, compound assignment lowering. Representative calls or macros include `impurem`, `FnOnce`, `f`, `a`, `blockm`, `b`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

compiletest directives: `edition:2015..2021`; inline expectations: ERROR cannot borrow `p` as mutable, ERROR cannot borrow.

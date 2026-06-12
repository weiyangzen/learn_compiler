# Research: sources/rust/tests/ui/borrowck/borrowck-assign-comp.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-assign-comp.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck assign comp. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `a`, `c`, `d`, `main`.
- structs: `Point`.
- type aliases: `of`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `a`, `x`, `c`, `d`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot assign to `p.x` because it is borrowed, ERROR cannot assign to `p` because it is borrowed, ERROR cannot assign to `p.y` because it is borrowed.

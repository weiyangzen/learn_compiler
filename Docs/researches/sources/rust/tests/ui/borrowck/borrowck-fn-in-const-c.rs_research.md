# Research: sources/rust/tests/ui/borrowck/borrowck-fn-in-const-c.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-fn-in-const-c.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck fn in const c. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `drop`, `broken`, `main`.
- structs: `DropString`.
- impls: `Drop for DropString`.
- constants/statics: `LOCAL_REF`, `str`.

## Control flow

The test is organized around entry through `main`, drop/destructor sequencing. Representative calls or macros include `drop`, `clear`, `push_str`, `broken`, `format`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR borrow may still be in use when destructor runs.

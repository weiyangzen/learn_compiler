# Research: sources/rust/tests/ui/borrowck/borrowck-partial-reinit-3.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-partial-reinit-3.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck partial reinit 3. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `drop`, `main`.
- structs: `Test`.
- impls: `Drop for Test`.

## Control flow

The test is organized around entry through `main`, drop/destructor sequencing. Representative calls or macros include `drop`, `main`, `mem::drop`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::mem`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ ERROR assign of moved value: `x.0`.

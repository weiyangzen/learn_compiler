# Research: sources/rust/tests/ui/borrowck/borrowck-loan-in-overloaded-op.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-loan-in-overloaded-op.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck loan in overloaded op. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `add`, `main`.
- structs: `Foo`.
- impls: `Add for Foo`.
- type aliases: `Output`.
- attributes/features: `feature(box_patterns)`, `derive(Clone)`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `feature`, `derive`, `Foo`, `add`, `Box::new`, `main`, `clone`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::ops::Add`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ ERROR borrow of moved value: `x`.

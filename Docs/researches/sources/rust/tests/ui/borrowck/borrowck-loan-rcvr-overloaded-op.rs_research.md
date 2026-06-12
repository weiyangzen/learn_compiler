# Research: sources/rust/tests/ui/borrowck/borrowck-loan-rcvr-overloaded-op.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-loan-rcvr-overloaded-op.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck loan rcvr overloaded op. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `add`, `times`, `a`, `b`, `main`.
- structs: `Point`.
- impls: `Add<isize> for Point`, `Point`.
- type aliases: `Output`.
- attributes/features: `derive(Copy, Clone)`.

## Control flow

The test is organized around entry through `main`, compound assignment lowering. Representative calls or macros include `derive`, `add`, `times`, `a`, `ok`, `b`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::ops::Add`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot use `p`, ERROR cannot borrow `p`.

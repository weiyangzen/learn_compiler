# Research: sources/rust/tests/ui/borrowck/accidentally-cloning-ref-borrow-error.rs

## Purpose

`sources/rust/tests/ui/borrowck/accidentally-cloning-ref-borrow-error.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on accidentally cloning ref borrow error. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `clone`, `foo`, `bar`, `main`.
- structs: `X`, `Y`, `Str`.
- impls: `Clone for X<T>`.
- attributes/features: `derive(Debug)`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `derive`, `clone`, `X`, `foo`, `is_none`, `println`, `main`, `bar`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot borrow `sm.x` as mutable, as it is behind a `&` reference, ERROR cannot borrow data in a `&` reference as mutable.

# Research: sources/rust/tests/ui/borrowck/borrowck-overloaded-index-and-overloaded-deref.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-overloaded-index-and-overloaded-deref.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck overloaded index and overloaded deref. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `index`, `deref`, `main`, `read`.
- structs: `MyVec`, `MyPtr`, `Foo`.
- impls: `Index<usize> for MyVec<T>`, `Deref for MyPtr<T>`.
- type aliases: `Output`, `Target`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `index`, `deref`, `main`, `read`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::ops::{Deref, Index}`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ ERROR cannot assign to `v` because it is borrowed.

# Research: sources/rust/tests/ui/borrowck/borrowck-overloaded-index-move-from-vec.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-overloaded-index-move-from-vec.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck overloaded index move from vec. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `index`, `main`.
- structs: `MyVec`.
- impls: `Index<usize> for MyVec<T>`.
- type aliases: `Output`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `index`, `main`, `vec`, `Box::new`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::ops::Index`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ ERROR cannot move out of index of `MyVec<Box<i32>>`.

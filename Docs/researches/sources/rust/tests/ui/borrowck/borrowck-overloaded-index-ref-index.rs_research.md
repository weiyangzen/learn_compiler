# Research: sources/rust/tests/ui/borrowck/borrowck-overloaded-index-ref-index.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-overloaded-index-ref-index.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck overloaded index ref index. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `index`, `index_mut`, `main`.
- structs: `Foo`, `Bar`.
- impls: `Index<`, `IndexMut<`, `Index<isize> for Bar`.
- type aliases: `Output`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `index`, `index_mut`, `main`, `to_string`, `println`, `drop`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::ops::{Index, IndexMut}`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ ERROR cannot borrow `s` as immutable because it is also borrowed as mutable, ^ ERROR cannot assign to data in an index of `Bar`.

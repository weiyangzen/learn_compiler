# Research: sources/rust/tests/ui/borrowck/borrowck-overloaded-index-move-index.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-overloaded-index-move-index.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck overloaded index move index. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `index`, `index_mut`, `main`, `use_mut`.
- structs: `Foo`, `Bar`.
- impls: `Index<String> for Foo`, `IndexMut<String> for Foo`, `Index<isize> for Bar`.
- type aliases: `Output`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `index`, `index_mut`, `main`, `to_string`, `println`, `use_mut`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::ops::{Index, IndexMut}`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ ERROR cannot move out of `s` because it is borrowed, | ERROR use of moved value: `s`.

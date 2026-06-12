# Research: sources/rust/tests/ui/borrowck/borrowck-overloaded-index-autoderef.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-overloaded-index-autoderef.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck overloaded index autoderef. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `index`, `index_mut`, `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `test7`, `test8`, and 4 more.
- structs: `Foo`, `Bar`.
- traits: `Fake`.
- impls: `Index<`, `IndexMut<`, `Fake for T`.
- type aliases: `Output`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `index`, `index_mut`, `test1`, `use_mut`, `test2`, `test3`, `test4`, `use_ref`, `test5`, `test6`, and 4 more. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::ops::{Index, IndexMut}`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot borrow, ERROR cannot assign.

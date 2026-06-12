# Research: sources/rust/tests/ui/borrowck/borrowck-object-lifetime.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-object-lifetime.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck object lifetime. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `borrowed`, `mut_borrowed`, `borrowed_receiver`, `mut_borrowed_receiver`, `mut_owned_receiver`, `imm_owned_receiver`, `main`, `use_mut`, `use_ref`.
- traits: `Foo`, `Fake`.
- impls: `Fake for T`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `borrowed`, `mut_borrowed`, `borrowed_receiver`, `use_ref`, `mut_borrowed_receiver`, `mut_owned_receiver`, `imm_owned_receiver`, `main`, `use_mut`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot borrow.

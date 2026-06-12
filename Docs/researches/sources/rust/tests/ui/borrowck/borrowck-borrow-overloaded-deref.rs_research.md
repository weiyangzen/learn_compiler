# Research: sources/rust/tests/ui/borrowck/borrowck-borrow-overloaded-deref.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-borrow-overloaded-deref.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck borrow overloaded deref. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `deref_imm`, `deref_mut1`, `deref_mut2`, `deref_extend`, `deref_extend_mut1`, `deref_extend_mut2`, `assign1`, `assign2`, `assign3`, `main`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `deref_imm`, `deref_mut1`, `deref_mut2`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::ops::Deref`, `std::rc::Rc`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot borrow, ERROR cannot assign.

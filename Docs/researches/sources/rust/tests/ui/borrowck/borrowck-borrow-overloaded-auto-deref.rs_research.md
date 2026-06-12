# Research: sources/rust/tests/ui/borrowck/borrowck-borrow-overloaded-auto-deref.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-borrow-overloaded-auto-deref.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck borrow overloaded auto deref. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `get`, `set`, `x_ref`, `y_mut`, `deref_imm_field`, `deref_mut_field1`, `deref_mut_field2`, `deref_extend_field`, `deref_extend_mut_field1`, `deref_extend_mut_field2`, and 13 more.
- structs: `Point`.
- impls: `Point`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `get`, `set`, `x_ref`, `y_mut`, `deref_imm_field`, `deref_mut_field1`, `deref_mut_field2`, `deref_extend_field`, `deref_extend_mut_field1`, `deref_extend_mut_field2`, and 7 more. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::ops::Deref`, `std::rc::Rc`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot borrow, ERROR cannot assign.

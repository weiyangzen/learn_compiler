# Research: sources/rust/tests/ui/borrowck/borrowck-loan-of-static-data-issue-27616.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-loan-of-static-data-issue-27616.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck loan of static data issue 27616. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `leak`, `evil`, `main`.
- constants/statics: `mut`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `mem::forget`, `evil`, `String::new`, `to_owned`, `println`, `main`, `leak`, `Box::new`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::mem`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift unsafe operations are deliberately present and must not hide the compiler behavior under test borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot assign.

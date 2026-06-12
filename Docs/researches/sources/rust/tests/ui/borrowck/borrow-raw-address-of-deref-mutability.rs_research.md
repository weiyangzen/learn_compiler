# Research: sources/rust/tests/ui/borrowck/borrow-raw-address-of-deref-mutability.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrow-raw-address-of-deref-mutability.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrow raw address of deref mutability. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `raw_reborrow`, `raw_reborrow_of_raw`, `main`.
- constants/statics: `i32`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `raw_reborrow`, `raw_reborrow_of_raw`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift unsafe operations are deliberately present and must not hide the compiler behavior under test borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot borrow.

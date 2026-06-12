# Research: sources/rust/tests/ui/autoref-autoderef/autoderef-box-no-add.rs

## Purpose

`sources/rust/tests/ui/autoref-autoderef/autoderef-box-no-add.rs` is a negative compiler UI case for method receiver adjustment, auto-borrow, and deref candidate search, centered on autoderef box no add. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`.
- structs: `Clam`, `Fish`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `structs`, `main`, `Box::new`, `println`, `assert_eq`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift

## Test/build signals

inline expectations: ^ ERROR cannot add `Box<isize>` to `Box<isize>`; runtime assertions are present.

# Research: sources/rust/tests/ui/borrowck/borrowck-pat-reassign-binding.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-pat-reassign-binding.rs` is a negative compiler UI case for pattern binding, match typing, destructuring, guards, and name resolution, centered on borrowck pat reassign binding. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`.

## Control flow

The test is organized around entry through `main`, match arm selection. Representative calls or macros include `main`, `drop`, `clone`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic pattern usefulness and binding-mode changes can silently change the scenario

## Test/build signals

inline expectations: ERROR cannot assign to `x` because it is borrowed.

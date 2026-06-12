# Research: sources/rust/tests/ui/borrowck/assign_mutable_fields.rs

## Purpose

`sources/rust/tests/ui/borrowck/assign_mutable_fields.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on assign mutable fields. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `assign_both_fields_and_use`, `assign_both_fields_the_use_var`, `main`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `FIXME`, `assign_both_fields_and_use`, `drop`, `assign_both_fields_the_use_var`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR.

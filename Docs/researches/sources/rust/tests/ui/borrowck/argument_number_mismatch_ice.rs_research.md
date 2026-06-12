# Research: sources/rust/tests/ui/borrowck/argument_number_mismatch_ice.rs

## Purpose

`sources/rust/tests/ui/borrowck/argument_number_mismatch_ice.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on argument number mismatch ice. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `example`, `main`.
- structs: `Test1`.
- traits: `Hello`.
- impls: `Hello for Test1`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `example`, `Test1`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ ERROR `&self` declaration in the impl, but not in the trait, ^ ERROR cannot assign to `*input`, which is behind a `&` reference.

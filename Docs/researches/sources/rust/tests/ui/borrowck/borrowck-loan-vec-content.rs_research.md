# Research: sources/rust/tests/ui/borrowck/borrowck-loan-vec-content.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-loan-vec-content.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck loan vec content. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `takes_imm_elt`, `has_mut_vec_and_does_not_try_to_change_it`, `has_mut_vec_but_tries_to_change_it`, `main`.

## Control flow

The test is organized around entry through `main`, or-pattern or closure flow. Representative calls or macros include `FnOnce`, `f`, `has_mut_vec_and_does_not_try_to_change_it`, `vec`, `takes_imm_elt`, `has_mut_vec_but_tries_to_change_it`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot borrow `v` as mutable.

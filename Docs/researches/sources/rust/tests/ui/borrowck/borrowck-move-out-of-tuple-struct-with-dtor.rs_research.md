# Research: sources/rust/tests/ui/borrowck/borrowck-move-out-of-tuple-struct-with-dtor.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-move-out-of-tuple-struct-with-dtor.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck move out of tuple struct with dtor. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `drop`, `move_in_match`, `move_in_let`, `move_in_fn_arg`, `main`.
- structs: `S`.
- traits: `S`.
- impls: `Drop for S`.
- attributes/features: `allow(unused)`.

## Control flow

The test is organized around entry through `main`, match arm selection, drop/destructor sequencing. Representative calls or macros include `allow`, `S`, `drop`, `move_in_match`, `to_string`, `move_in_let`, `move_in_fn_arg`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ ERROR cannot move out of type `S`, which implements the `Drop` trait.

# Research: sources/rust/tests/ui/borrowck/borrowck-assign-to-andmut-in-borrowed-loc.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-assign-to-andmut-in-borrowed-loc.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck assign to andmut in borrowed loc. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `copy_borrowed_ptr`, `main`.
- structs: `S`.

## Control flow

The test is organized around entry through `main`, compound assignment lowering. Representative calls or macros include `borrowed`, `main`, `copy_borrowed_ptr`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ ERROR cannot use `*y.pointer`, | ERROR cannot assign to `*y.pointer`.

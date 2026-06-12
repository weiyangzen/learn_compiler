# Research: sources/rust/tests/ui/borrowck/borrowck-no-cycle-in-exchange-heap.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-no-cycle-in-exchange-heap.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck no cycle in exchange heap. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`.
- structs: `Node_`.
- enums: `Cycle`.

## Control flow

The test is organized around entry through `main`, match arm selection, auto-deref or overloaded deref adjustment. Representative calls or macros include `Node`, `main`, `Box::new`, `Cycle::Node`, `cycle`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot move out of.

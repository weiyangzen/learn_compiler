# Research: sources/rust/tests/ui/borrowck/borrowck-borrowed-uniq-rvalue-2.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-borrowed-uniq-rvalue-2.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck borrowed uniq rvalue 2. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `drop`, `defer`, `main`.
- structs: `Defer`.
- impls: `Drop for Defer<`.

## Control flow

The test is organized around entry through `main`, while-loop condition/body typing, drop/destructor sequencing. Representative calls or macros include `drop`, `println`, `main`, `defer`, `vec`, `world`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift unsafe operations are deliberately present and must not hide the compiler behavior under test borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR temporary value dropped while borrowed.

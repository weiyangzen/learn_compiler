# Research: sources/rust/tests/ui/borrowck/borrowck-field-sensitivity.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-field-sensitivity.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck field sensitivity. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `deref_after_move`, `deref_after_fu_move`, `borrow_after_move`, `borrow_after_fu_move`, `move_after_borrow`, `fu_move_after_borrow`, `mut_borrow_after_mut_borrow`, `move_after_move`, `move_after_fu_move`, `fu_move_after_move`, and 5 more.
- structs: `A`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `deref_after_move`, `Box::new`, `drop`, `deref_after_fu_move`, `borrow_after_move`, `borrow_after_fu_move`, `move_after_borrow`, `fu_move_after_borrow`, `mut_borrow_after_mut_borrow`, `move_after_move`, and 7 more. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR use of moved value: `x.b`, ERROR borrow of moved value: `x.b`, ERROR cannot move out of `x.b` because it is borrowed, ERROR cannot borrow `x.a` as mutable more than once at a time, ERROR E0381.

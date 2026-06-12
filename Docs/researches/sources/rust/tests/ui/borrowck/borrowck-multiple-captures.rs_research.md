# Research: sources/rust/tests/ui/borrowck/borrowck-multiple-captures.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-multiple-captures.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck multiple captures. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `borrow`, `different_vars_after_borrows`, `different_vars_after_moves`, `same_var_after_borrow`, `same_var_after_move`, `main`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `different_vars_after_borrows`, `Box::new`, `thread::spawn`, `drop`, `borrow`, `different_vars_after_moves`, `same_var_after_borrow`, `same_var_after_move`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::thread`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ ERROR cannot move out of `x1` because it is borrowed, | ERROR cannot move out of `x2` because it is borrowed, ^ ERROR use of moved value: `x1`, | ERROR use of moved value: `x2`, ^ ERROR cannot move out of `x` because it is borrowed, ERROR use of moved value: `x`, ^ ERROR use of moved value: `x`.

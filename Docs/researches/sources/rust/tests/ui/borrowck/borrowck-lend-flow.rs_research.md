# Research: sources/rust/tests/ui/borrowck/borrowck-lend-flow.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-lend-flow.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck lend flow. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `borrow`, `borrow_mut`, `cond`, `for_func`, `produce`, `inc`, `pre_freeze`, `post_freeze`, `main`, `use_mut`, and 1 more.
- traits: `Fake`.
- impls: `Fake for T`.
- constants/statics: `alias`.

## Control flow

The test is organized around entry through `main`, panic path, auto-deref or overloaded deref adjustment. Representative calls or macros include `borrow`, `borrow_mut`, `cond`, `panic`, `FnOnce`, `inc`, `Box::new`, `pre_freeze`, `use_ref`, `post_freeze`, and 2 more. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift panic formatting and symbol names are target- and debug-info-sensitive borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot borrow.

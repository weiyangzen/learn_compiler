# Research: sources/rust/tests/ui/borrowck/borrowck-move-out-of-overloaded-auto-deref.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-move-out-of-overloaded-auto-deref.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck move out of overloaded auto deref. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `main`, `Rc::new`, `vec`, `into_iter`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::rc::Rc`; standard library APIs.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ ERROR [E0507].

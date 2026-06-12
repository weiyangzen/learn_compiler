# Research: sources/rust/tests/ui/borrowck/borrowck-borrowed-uniq-rvalue.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-borrowed-uniq-rvalue.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck borrowed uniq rvalue. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`.

## Control flow

The test is organized around entry through `main`, while-loop condition/body typing, auto-deref or overloaded deref adjustment. Representative calls or macros include `main`, `HashMap::new`, `insert`, `Box::new`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::collections::HashMap`; standard library APIs.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR temporary value dropped while borrowed.

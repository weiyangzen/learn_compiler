# Research: sources/rust/tests/ui/borrowck/borrowck-report-with-custom-diagnostic.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-report-with-custom-diagnostic.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck report with custom diagnostic. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`, `foo`, `bar`, `use_mut`, `use_ref`.
- traits: `Fake`.
- impls: `Fake for T`.
- attributes/features: `allow(dead_code)`.

## Control flow

The test is organized around entry through `main`, match arm selection, or-pattern or closure flow. Representative calls or macros include `allow`, `main`, `use_ref`, `use_mut`, `foo`, `bar`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ NOTE mutable borrow occurs here, ERROR cannot borrow, ^ NOTE immutable borrow occurs here, ^ NOTE first mutable borrow occurs here, ^ NOTE second mutable borrow occurs here.

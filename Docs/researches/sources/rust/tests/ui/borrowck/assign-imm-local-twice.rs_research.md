# Research: sources/rust/tests/ui/borrowck/assign-imm-local-twice.rs

## Purpose

`sources/rust/tests/ui/borrowck/assign-imm-local-twice.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on assign imm local twice. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `main`, `println`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ HELP consider making this binding mutable, | SUGGESTION mut, ^ NOTE first assignment, ^ ERROR cannot assign twice to immutable variable, | NOTE cannot assign twice to immutable.

# Research: sources/rust/tests/ui/binding/irrefutable-if-let-without-else.rs

## Purpose

`sources/rust/tests/ui/binding/irrefutable-if-let-without-else.rs` is a negative compiler UI case for pattern binding, match typing, destructuring, guards, and name resolution, centered on irrefutable if let without else. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `foo`, `bar`, `baz`, `main`.
- structs: `Struct`.
- enums: `Enum`.

## Control flow

The test is organized around entry through `main`, conditional pattern binding through `if let`. Representative calls or macros include `Variant`, `Struct`, `foo`, `Enum::Variant`, `bar`, `baz`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift pattern usefulness and binding-mode changes can silently change the scenario

## Test/build signals

inline expectations: ERROR `if` may be missing an `else` clause.

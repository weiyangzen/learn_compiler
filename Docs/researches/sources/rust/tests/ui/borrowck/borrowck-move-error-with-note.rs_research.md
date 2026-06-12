# Research: sources/rust/tests/ui/borrowck/borrowck-move-error-with-note.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-move-error-with-note.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck move error with note. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `blah`, `drop`, `move_in_match`, `free`, `blah2`, `main`.
- structs: `S`, `A`.
- enums: `Foo`.
- traits: `S`.
- impls: `Drop for S`.
- attributes/features: `allow(unused)`.

## Control flow

The test is organized around entry through `main`, match arm selection, drop/destructor sequencing, auto-deref or overloaded deref adjustment. Representative calls or macros include `allow`, `Foo1`, `Foo2`, `blah`, `Foo::Foo1`, `Box::new`, `Foo::Foo2`, `drop`, `println`, `move_in_match`, and 4 more. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot move out of, ^ ERROR cannot move out of type `S`, which implements the `Drop` trait.

# Research: sources/rust/tests/ui/borrowck/borrowck-describe-lvalue.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-describe-lvalue.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck describe lvalue. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `x`, `main`, `bump`, `bump2`, `foo`.
- structs: `Foo`, `Bar`, `F`, `S`, `Block`, `Block2`.
- enums: `Baz`, `E`.
- impls: `Foo`, `Bar`, `Baz`.
- constants/statics: `u8`.

## Control flow

The test is organized around entry through `main`, panic path, match arm selection, or-pattern or closure flow, auto-deref or overloaded deref adjustment. Representative calls or macros include `Bar`, `X`, `x`, `Baz::X`, `main`, `drop`, `Box::new`, `println`, `panic`, `A`, and 4 more. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift panic formatting and symbol names are target- and debug-info-sensitive unsafe operations are deliberately present and must not hide the compiler behavior under test borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot use `f.x` because it was mutably borrowed, ERROR cannot use `g.0` because it was mutably borrowed, ERROR cannot use `h.0` because it was mutably borrowed, ERROR cannot use `e.0` because it was mutably borrowed, ERROR cannot use `u.a` because it was mutably borrowed, ^ ERROR cannot use `e.0` because it was mutably borrowed, ^ ERROR cannot use `v[..]` because it was mutably borrowed, ^ ERROR cannot use `e` because it was mutably borrowed, and 10 more.

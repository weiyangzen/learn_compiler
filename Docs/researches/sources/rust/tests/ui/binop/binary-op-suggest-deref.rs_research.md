# Research: sources/rust/tests/ui/binop/binary-op-suggest-deref.rs

## Purpose

`sources/rust/tests/ui/binop/binary-op-suggest-deref.rs` is a negative compiler UI case for binary/unary operator typing, overloading, evaluation order, and diagnostics, centered on binary op suggest deref. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `foo`, `bar`, `baz`, `qux`, `main`.
- structs: `Foo`.
- constants/statics: `FOO`.
- attributes/features: `allow(dead_code)`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `allow`, `foo`, `bar`, `Box::new`, `baz`, `to_owned`, `qux`, `to_string`, `into_boxed_str`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift operator trait resolution or coercion changes can affect the expected type errors

## Test/build signals

inline expectations: ^ ERROR mismatched types [E0308], ^ERROR can't compare `&&{integer}` with `{integer}` [E0277], ^ERROR can't compare `&{integer}` with `{integer}` [E0277], ^ERROR can't compare `&&&&&&{integer}` with `{integer}` [E0277], ^ERROR can't compare `&Box<{integer}>` with `{integer}` [E0277], ^ERROR can't compare `&Box<&Box<&{integer}>>` with `{integer}` [E0277], ^ERROR can't compare `{integer}` with `&&{integer}` [E0277], ^ERROR can't compare `{integer}` with `&{integer}` [E0277], and 12 more.

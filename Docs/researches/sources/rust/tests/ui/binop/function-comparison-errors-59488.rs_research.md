# Research: sources/rust/tests/ui/binop/function-comparison-errors-59488.rs

## Purpose

`sources/rust/tests/ui/binop/function-comparison-errors-59488.rs` is a negative compiler UI case for binary/unary operator typing, overloading, evaluation order, and diagnostics, centered on function comparison errors 59488. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `foo`, `bar`, `main`.
- enums: `Foo`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `foo`, `bar`, `Bar`, `main`, `assert_eq`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift operator trait resolution or coercion changes can affect the expected type errors

## Test/build signals

inline expectations: ^ ERROR binary operation `>` cannot be applied to type `fn() -> i32 {foo}` [E0369], | ERROR mismatched types [E0308], ^ ERROR binary operation `>` cannot be applied to type `fn(i64) -> i64 {bar}` [E0369], ^ ERROR binary operation `==` cannot be applied to type `fn(usize) -> Foo {Foo::Bar}` [E0369], | ERROR `fn(usize) -> Foo {Foo::Bar}` doesn't implement `Debug` [E0277]; runtime assertions are present.

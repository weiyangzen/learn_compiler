# Research: sources/rust/tests/ui/borrowck/borrowck-closures-mut-and-imm.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-closures-mut-and-imm.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck closures mut and imm. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `get`, `set`, `a`, `b`, `c`, `d`, `e`, `f`, `g`, `h`, and 1 more.
- structs: `Foo`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `get`, `set`, `a`, `drop`, `b`, `c`, `d`, `e`, `f`, `Box::new`, and 3 more. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

compiletest directives: `edition:2015..2021`; inline expectations: ^ ERROR cannot borrow `x` as immutable because it is also borrowed as mutable, ^ ERROR cannot assign to `x` because it is borrowed, ^ ERROR cannot assign to `*x` because it is borrowed, ^ ERROR cannot assign to `*x.f` because it is borrowed, ^ ERROR cannot borrow `x` as mutable because it is also borrowed as immutable.

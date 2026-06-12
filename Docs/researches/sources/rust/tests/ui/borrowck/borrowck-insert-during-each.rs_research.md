# Research: sources/rust/tests/ui/borrowck/borrowck-insert-during-each.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-insert-during-each.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck insert during each. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `foo`, `bar`, `main`.
- structs: `Foo`.
- impls: `Foo`.

## Control flow

The test is organized around entry through `main`, iterator loop, or-pattern or closure flow. Representative calls or macros include `FnMut`, `fun`, `bar`, `foo`, `insert`, `main`, `HashSet::new`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::collections::HashSet`; standard library APIs.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

compiletest directives: `edition:2015..2021`; inline expectations: ^ ERROR cannot borrow `*f` as mutable, ERROR closure requires unique access to `f`.

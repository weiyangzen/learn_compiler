# Research: sources/rust/tests/ui/borrowck/borrowck-closures-unique-imm.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-closures-unique-imm.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck closures unique imm. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`, `use_mut`, `use_ref`.
- structs: `Foo`.
- traits: `Fake`.
- impls: `Fake for T`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `main`, `use_ref`, `r`, `use_mut`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

compiletest directives: `edition:2015..2021`; inline expectations: ERROR cannot borrow.

# Research: sources/rust/tests/ui/borrowck/already-borrowed-as-mutable-if-let-133941.rs

## Purpose

`sources/rust/tests/ui/borrowck/already-borrowed-as-mutable-if-let-133941.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on already borrowed as mutable if let 133941. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `drop`, `f`, `g`, `main`.
- structs: `Bar`, `Foo`.
- impls: `Drop for Bar<`, `Foo`.

## Control flow

The test is organized around entry through `main`, conditional pattern binding through `if let`, while-loop condition/body typing, drop/destructor sequencing. Representative calls or macros include `drop`, `Foo`, `f`, `g`, `main`, `matches`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::marker::PhantomData`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ HELP matches!, ^ ERROR [E0499].

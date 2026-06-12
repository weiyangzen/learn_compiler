# Research: sources/rust/tests/ui/borrowck/borrowck-overloaded-call.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-overloaded-call.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck overloaded call. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `call`, `call_mut`, `call_once`, `f`, `g`, `h`, `main`, `use_mut`.
- structs: `SFn`, `SFnMut`, `SFnOnce`.
- impls: `Fn<`, `FnMut<`, `FnOnce<`.
- type aliases: `Output`.
- attributes/features: `feature(fn_traits, unboxed_closures)`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `feature`, `call`, `call_mut`, `call_once`, `len`, `f`, `s`, `use_mut`, `g`, `h`, and 2 more. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::ops::{Fn, FnMut, FnOnce}`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot borrow `s` as immutable because it is also borrowed as mutable, ERROR cannot borrow `s` as mutable, as it is not declared as mutable, ERROR use of moved value: `s`.

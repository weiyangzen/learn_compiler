# Research: sources/rust/tests/ui/borrowck/array-disjoint-borrows-issue-135671.rs

## Purpose

`sources/rust/tests/ui/borrowck/array-disjoint-borrows-issue-135671.rs` is a compile-pass regression for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on array disjoint borrows issue 135671. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `one`, `two`, `three`, `main`.
- structs: `Test`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `one`, `two`, `std::mem::swap`, `three`, `main`. Successful compilation or the emitted diagnostics provide the result.

## Dependencies

standard library APIs.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

compiletest directives: `check-pass`.

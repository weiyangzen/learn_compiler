# Research: sources/rust/tests/ui/borrowck/borrowck-rvalues-mutable.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-rvalues-mutable.rs` is a run-pass regression for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck rvalues mutable. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `new`, `inc`, `get`, `get_and_inc`, `main`.
- structs: `Counter`.
- impls: `Counter`.

## Control flow

The test is organized around entry through `main`, compound assignment lowering. Representative calls or macros include `new`, `get`, `get_and_inc`, `main`, `Counter::new`, `assert_eq`, `inc`. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

compiletest directives: `run-pass`; runtime assertions are present.

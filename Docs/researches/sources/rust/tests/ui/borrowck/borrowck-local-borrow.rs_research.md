# Research: sources/rust/tests/ui/borrowck/borrowck-local-borrow.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-local-borrow.rs` is a compiler UI regression for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck local borrow. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`.

## Control flow

The test is organized around entry through `main`, subprocess execution, panic path. Representative calls or macros include `main`, `panic`. Successful compilation or the emitted diagnostics provide the result.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

platform and harness directives are part of the test contract panic formatting and symbol names are target- and debug-info-sensitive borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

compiletest directives: `needs-subprocess`.

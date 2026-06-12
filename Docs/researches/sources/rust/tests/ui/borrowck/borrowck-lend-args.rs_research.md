# Research: sources/rust/tests/ui/borrowck/borrowck-lend-args.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-lend-args.rs` is a run-pass regression for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck lend args. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `borrow`, `borrow_from_arg_imm_ref`, `borrow_from_arg_mut_ref`, `borrow_from_arg_copy`, `main`.
- attributes/features: `allow(dead_code)`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `allow`, `borrow`, `borrow_from_arg_imm_ref`, `borrow_from_arg_mut_ref`, `borrow_from_arg_copy`, `main`. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

compiletest directives: `run-pass`.

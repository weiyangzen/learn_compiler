# Research: sources/rust/tests/ui/borrowck/borrowck-pat-enum.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-pat-enum.rs` is a run-pass regression for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck pat enum. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `match_ref`, `match_ref_unused`, `impure`, `match_imm_reg`, `match_mut_reg`, `main`.
- attributes/features: `allow(dead_code)`.

## Control flow

The test is organized around entry through `main`, match arm selection. Representative calls or macros include `allow`, `match_ref`, `match_ref_unused`, `impure`, `match_imm_reg`, `match_mut_reg`, `main`. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

compiletest directives: `run-pass`.

# Research: sources/rust/tests/ui/binding/ref-pattern-drop-behavior-8860.rs

## Purpose

`sources/rust/tests/ui/binding/ref-pattern-drop-behavior-8860.rs` is a run-pass regression for pattern binding, match typing, destructuring, guards, and name resolution, centered on ref pattern drop behavior 8860. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `drop`, `f`, `g`, `do_test`, `main`.
- structs: `S`, `T`.
- impls: `Drop for S`, `Drop for T`.
- constants/statics: `mut`.
- attributes/features: `allow(static_mut_refs)`, `allow(dead_code)`.

## Control flow

The test is organized around entry through `main`, drop/destructor sequencing, compound assignment lowering. Representative calls or macros include `FIXME`, `allow`, `drop`, `f`, `g`, `do_test`, `assert_eq`, `main`. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away unsafe operations are deliberately present and must not hide the compiler behavior under test pattern usefulness and binding-mode changes can silently change the scenario

## Test/build signals

compiletest directives: `run-pass`; runtime assertions are present.

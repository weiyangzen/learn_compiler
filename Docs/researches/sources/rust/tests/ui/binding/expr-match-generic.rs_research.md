# Research: sources/rust/tests/ui/binding/expr-match-generic.rs

## Purpose

`sources/rust/tests/ui/binding/expr-match-generic.rs` is a run-pass regression for pattern binding, match typing, destructuring, guards, and name resolution, centered on expr match generic. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `test_generic`, `test_bool`, `compare_bool`, `test_rec`, `compare_rec`, `main`.
- structs: `Pair`.
- type aliases: `compare`.
- attributes/features: `allow(non_camel_case_types)`, `derive(Clone)`.

## Control flow

The test is organized around entry through `main`, panic path, match arm selection. Representative calls or macros include `allow`, `clone`, `panic`, `assert`, `eq`, `test_bool`, `compare_bool`, `derive`, `test_rec`, `compare_rec`, and 1 more. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away panic formatting and symbol names are target- and debug-info-sensitive pattern usefulness and binding-mode changes can silently change the scenario

## Test/build signals

compiletest directives: `run-pass`; runtime assertions are present.

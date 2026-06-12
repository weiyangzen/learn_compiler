# Research: sources/rust/tests/ui/borrowck/borrowck-macro-interaction-issue-6304.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-macro-interaction-issue-6304.rs` is a run-pass regression for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck macro interaction issue 6304. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `elaborate_stm`, `check_id`, `main`.
- structs: `Foo`.
- enums: `Bar`.
- impls: `Foo`.
- macros: `declare`.
- attributes/features: `allow(dead_code)`, `allow(unused_variables)`, `allow(unconditional_recursion)`, `feature(box_patterns)`.

## Control flow

The test is organized around entry through `main`, panic path, match arm selection, auto-deref or overloaded deref adjustment. Representative calls or macros include `allow`, `feature`, `Bar2`, `elaborate_stm`, `macro_rules`, `check_id`, `Box::new`, `Bar::Bar2`, `declare`, `panic`, and 1 more. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away panic formatting and symbol names are target- and debug-info-sensitive borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

compiletest directives: `run-pass`.

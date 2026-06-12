# Research: sources/rust/tests/ui/closures/2229_closure_analysis/match/auxiliary/partial_move_drop_order_lib.rs

## Purpose
Exercises RFC 2229 closure capture analysis, including disjoint field capture, pattern matching captures, migration diagnostics, borrow checking, drop order, and edition-sensitive behavior. It acts as an auxiliary crate or fixture compiled for another UI test. The concrete case is `partial_move_drop_order_lib.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 11 lines and is classified as `closure-2229` based on its listed path.

## Important APIs/data structures
- Declared items include struct `LoudDrop`, implementation block `impl Drop for LoudDrop {`, function `drop`, enum `ExtNonExhaustive`.
- Language surfaces exercised: macros, lifetimes/regions.

## Control flow
- The file is organized around helper functions `drop`.

## Dependencies
- No external crate dependency, aux-build directive, or crate-level feature gate was detected in the source text.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The file is intended to compile as an auxiliary crate for another UI test rather than as a standalone diagnostic test.
- The main rustc integration points are upvar capture analysis, MIR fake reads, migration lints, borrow checking, drop elaboration, and edition-specific closure behavior.

## Risks
- RFC 2229 tests are sensitive to closure capture precision, fake reads, drop order, migration lint wording, edition mode, and borrow-checker span selection.

## Test/build signals
- No explicit compiletest directive was found; default UI-test compilation and expected-stderr comparison likely define the signal.
- No `//~` expected-error annotations were detected in the source.
- This research pass was static only; it did not execute rustc or compiletest.

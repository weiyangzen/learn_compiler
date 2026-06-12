# Research: sources/rust/tests/ui/closures/2229_closure_analysis/match/partial-move.rs

## Purpose
Exercises RFC 2229 closure capture analysis, including disjoint field capture, pattern matching captures, migration diagnostics, borrow checking, drop order, and edition-sensitive behavior. It is primarily a diagnostic/negative regression test. The concrete case is `partial-move.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 116 lines and is classified as `closure-2229` based on its listed path.

## Important APIs/data structures
- Declared items include struct `Struct`, enum `Enum`, enum `TwoVariants`, enum `NonExhaustive`, function `test_enum1`, function `test_enum2`, function `test_struct`, function `test_two_variants`, function `test_non_exhaustive1`, function `test_non_exhaustive2`, function `test_ext`, function `main`.
- Language surfaces exercised: `as` casts, closures, macros, pattern matching, lifetimes/regions, edition gates.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.
- Cast expressions force rustc to validate source and target types, including primitive categories, pointer width, metadata, and region constraints.
- Match or pattern constructs create partial moves, borrows, and fake reads that feed into capture and borrow checking.

## Dependencies
- Detected dependency/configuration hooks: `@ edition:2021`; `@ aux-build:partial_move_lib.rs`; `extern crate partial_move_lib`; `use partial_move_lib::ExtNonExhaustive`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- `aux-build` directives connect this test to separately compiled helper crates in the same UI-test area.
- The main rustc integration points are upvar capture analysis, MIR fake reads, migration lints, borrow checking, drop elaboration, and edition-specific closure behavior.

## Risks
- RFC 2229 tests are sensitive to closure capture precision, fake reads, drop order, migration lint wording, edition mode, and borrow-checker span selection.
- Pattern-based captures can change when match ergonomics, partial moves, or non-exhaustive matching rules are adjusted.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ edition:2021`; `@ aux-build:partial_move_lib.rs`.
- Expected diagnostic annotations: 3; representative annotations include `^ ERROR: closure may outlive the current function, but it borrows `x.0``.
- This research pass was static only; it did not execute rustc or compiletest.

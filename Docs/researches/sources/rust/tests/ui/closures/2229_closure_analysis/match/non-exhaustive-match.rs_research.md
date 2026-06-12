# Research: sources/rust/tests/ui/closures/2229_closure_analysis/match/non-exhaustive-match.rs

## Purpose
Exercises RFC 2229 closure capture analysis, including disjoint field capture, pattern matching captures, migration diagnostics, borrow checking, drop order, and edition-sensitive behavior. It is primarily a diagnostic/negative regression test. The concrete case is `non-exhaustive-match.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 56 lines and is classified as `closure-2229` based on its listed path.

## Important APIs/data structures
- Declared items include enum `L1`, enum `L2`, function `foo`, function `bar`, function `main`.
- Language surfaces exercised: `as` casts, closures, macros, pattern matching, edition gates.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.
- Cast expressions force rustc to validate source and target types, including primitive categories, pointer width, metadata, and region constraints.
- Match or pattern constructs create partial moves, borrows, and fake reads that feed into capture and borrow checking.

## Dependencies
- Detected dependency/configuration hooks: `@ edition:2021`; `@ aux-build:match_non_exhaustive_lib.rs`; `extern crate match_non_exhaustive_lib`; `use match_non_exhaustive_lib::{E1, E2, E3, E4}`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- `aux-build` directives connect this test to separately compiled helper crates in the same UI-test area.
- The main rustc integration points are upvar capture analysis, MIR fake reads, migration lints, borrow checking, drop elaboration, and edition-specific closure behavior.

## Risks
- RFC 2229 tests are sensitive to closure capture precision, fake reads, drop order, migration lint wording, edition mode, and borrow-checker span selection.
- Pattern-based captures can change when match ergonomics, partial moves, or non-exhaustive matching rules are adjusted.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ edition:2021`; `@ aux-build:match_non_exhaustive_lib.rs`.
- Expected diagnostic annotations: 5; representative annotations include `^ ERROR: non-exhaustive patterns: `L1::B` not covered [E0004]`, `^ ERROR: non-exhaustive patterns: type `E1` is non-empty [E0004]`, `^ ERROR: non-exhaustive patterns: `_` not covered [E0004]`, `^ ERROR: cannot move out of `l2` because it is borrowed`, `^ ERROR: cannot move out of `e3` because it is borrowed`.
- This research pass was static only; it did not execute rustc or compiletest.

# Research: sources/rust/tests/ui/closures/2229_closure_analysis/match/if-let-guards-errors.rs

## Purpose
Exercises RFC 2229 closure capture analysis, including disjoint field capture, pattern matching captures, migration diagnostics, borrow checking, drop order, and edition-sensitive behavior. It is primarily a diagnostic/negative regression test. The file uses compiletest revisions to compare multiple configurations. The concrete case is `if-let-guards-errors.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 36 lines and is classified as `closure-2229` based on its listed path.

## Important APIs/data structures
- Declared items include function `if_let_ref_mut`, function `if_let_move`, enum `E`, function `main`.
- Language surfaces exercised: closures, pattern matching, generic parameters, lifetimes/regions, edition gates.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.
- Match or pattern constructs create partial moves, borrows, and fake reads that feed into capture and borrow checking.

## Dependencies
- Detected dependency/configuration hooks: `@ revisions: e2018 e2021`; `#![allow(irrefutable_let_patterns)]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- Compiletest revisions run the same source under multiple flag sets and compare per-revision annotations.
- The main rustc integration points are upvar capture analysis, MIR fake reads, migration lints, borrow checking, drop elaboration, and edition-specific closure behavior.

## Risks
- RFC 2229 tests are sensitive to closure capture precision, fake reads, drop order, migration lint wording, edition mode, and borrow-checker span selection.
- Pattern-based captures can change when match ergonomics, partial moves, or non-exhaustive matching rules are adjusted.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ revisions: e2018 e2021`; `@[e2018] edition:2018`; `@[e2021] edition:2021`.
- Expected diagnostic annotations: 2; representative annotations include `^ ERROR cannot move out of `value` because it is borrowed`, `^ ERROR use of moved value: `value``.
- This research pass was static only; it did not execute rustc or compiletest.

# Research: sources/rust/tests/ui/closures/2229_closure_analysis/only-inhabited-variant.rs

## Purpose
Exercises RFC 2229 closure capture analysis, including disjoint field capture, pattern matching captures, migration diagnostics, borrow checking, drop order, and edition-sensitive behavior. It is primarily a diagnostic/negative regression test. The file uses compiletest revisions to compare multiple configurations. The concrete case is `only-inhabited-variant.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 24 lines and is classified as `closure-2229` based on its listed path.

## Important APIs/data structures
- Declared items include function `main`.
- Language surfaces exercised: `as` casts, closures, cfg attributes, macros, pattern matching, assertions, edition gates.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.
- Cast expressions force rustc to validate source and target types, including primitive categories, pointer width, metadata, and region constraints.
- Match or pattern constructs create partial moves, borrows, and fake reads that feed into capture and borrow checking.

## Dependencies
- Detected dependency/configuration hooks: `@ revisions: normal exhaustive_patterns`; `@ edition:2021`; `#![cfg_attr(exhaustive_patterns, feature(exhaustive_patterns))]`; `#![feature(never_type)]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- Compiletest revisions run the same source under multiple flag sets and compare per-revision annotations.
- The main rustc integration points are upvar capture analysis, MIR fake reads, migration lints, borrow checking, drop elaboration, and edition-specific closure behavior.

## Risks
- RFC 2229 tests are sensitive to closure capture precision, fake reads, drop order, migration lint wording, edition mode, and borrow-checker span selection.
- Pattern-based captures can change when match ergonomics, partial moves, or non-exhaustive matching rules are adjusted.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ revisions: normal exhaustive_patterns`; `@ edition:2021`.
- Expected diagnostic annotations: 1; representative annotations include `^ ERROR: cannot borrow `r` as mutable more than once at a time`.
- Runtime assertions are part of the pass signal when the file is run.
- This research pass was static only; it did not execute rustc or compiletest.

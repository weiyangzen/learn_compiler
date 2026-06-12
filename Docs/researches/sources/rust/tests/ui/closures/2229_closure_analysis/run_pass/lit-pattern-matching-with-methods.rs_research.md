# Research: sources/rust/tests/ui/closures/2229_closure_analysis/run_pass/lit-pattern-matching-with-methods.rs

## Purpose
Exercises RFC 2229 closure capture analysis, including disjoint field capture, pattern matching captures, migration diagnostics, borrow checking, drop order, and edition-sensitive behavior. It is a positive/pass-oriented regression test. The concrete case is `lit-pattern-matching-with-methods.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 29 lines and is classified as `closure-2229` based on its listed path.

## Important APIs/data structures
- Declared items include function `main`.
- Language surfaces exercised: closures, macros, pattern matching, assertions, edition gates, target cfgs.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.
- Match or pattern constructs create partial moves, borrows, and fake reads that feed into capture and borrow checking.

## Dependencies
- Detected dependency/configuration hooks: `@ edition:2021`; `#![warn(unused)]`; `#![feature(rustc_attrs)]`; `use std::collections::BTreeMap`; `use std::panic::{catch_unwind, AssertUnwindSafe}`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are upvar capture analysis, MIR fake reads, migration lints, borrow checking, drop elaboration, and edition-specific closure behavior.

## Risks
- RFC 2229 tests are sensitive to closure capture precision, fake reads, drop order, migration lint wording, edition mode, and borrow-checker span selection.
- Pattern-based captures can change when match ergonomics, partial moves, or non-exhaustive matching rules are adjusted.

## Test/build signals
- Compiletest directives present: `@ edition:2021`; `@check-pass`.
- No `//~` expected-error annotations were detected in the source.
- Runtime assertions are part of the pass signal when the file is run.
- This research pass was static only; it did not execute rustc or compiletest.

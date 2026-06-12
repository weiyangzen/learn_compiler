# Research: sources/rust/tests/ui/closures/2229_closure_analysis/migrations/closure-body-macro-fragment.rs

## Purpose
Exercises RFC 2229 closure capture analysis, including disjoint field capture, pattern matching captures, migration diagnostics, borrow checking, drop order, and edition-sensitive behavior. It is a positive/pass-oriented regression test. The concrete case is `closure-body-macro-fragment.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 32 lines and is classified as `closure-2229` based on its listed path.

## Important APIs/data structures
- Declared items include struct `Foo`, implementation block `impl Drop for Foo {`, function `drop`, macro `m`, function `main`.
- Language surfaces exercised: closures, macros, pattern matching, edition gates.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.
- Match or pattern constructs create partial moves, borrows, and fake reads that feed into capture and borrow checking.

## Dependencies
- Detected dependency/configuration hooks: `@ edition:2018`; `#![warn(rust_2021_compatibility)]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are upvar capture analysis, MIR fake reads, migration lints, borrow checking, drop elaboration, and edition-specific closure behavior.

## Risks
- RFC 2229 tests are sensitive to closure capture precision, fake reads, drop order, migration lint wording, edition mode, and borrow-checker span selection.
- Pattern-based captures can change when match ergonomics, partial moves, or non-exhaustive matching rules are adjusted.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ run-rustfix`; `@ edition:2018`; `@ check-pass`.
- Expected diagnostic annotations: 2; representative annotations include `^ WARNING: drop order`, `^ HELP: add a dummy`.
- Rustfix applicability or suggestion output is part of the expected test signal.
- This research pass was static only; it did not execute rustc or compiletest.

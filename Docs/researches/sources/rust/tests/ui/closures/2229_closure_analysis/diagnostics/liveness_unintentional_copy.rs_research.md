# Research: sources/rust/tests/ui/closures/2229_closure_analysis/diagnostics/liveness_unintentional_copy.rs

## Purpose
Exercises RFC 2229 closure capture analysis, including disjoint field capture, pattern matching captures, migration diagnostics, borrow checking, drop order, and edition-sensitive behavior. It is a positive/pass-oriented regression test. The concrete case is `liveness_unintentional_copy.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 49 lines and is classified as `closure-2229` based on its listed path.

## Important APIs/data structures
- Declared items include struct `MyStruct`, function `unintentional_copy_one`, function `unintentional_copy_two`, function `main`.
- Language surfaces exercised: closures, pattern matching, edition gates.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.
- Match or pattern constructs create partial moves, borrows, and fake reads that feed into capture and borrow checking.

## Dependencies
- Detected dependency/configuration hooks: `@ edition:2021`; `#![warn(unused)]`; `#![allow(dead_code)]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are upvar capture analysis, MIR fake reads, migration lints, borrow checking, drop elaboration, and edition-specific closure behavior.

## Risks
- RFC 2229 tests are sensitive to closure capture precision, fake reads, drop order, migration lint wording, edition mode, and borrow-checker span selection.
- Pattern-based captures can change when match ergonomics, partial moves, or non-exhaustive matching rules are adjusted.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ edition:2021`; `@ check-pass`.
- Expected diagnostic annotations: 12; representative annotations include `^ WARN unused variable: `a``, `^ WARN unused variable: `last``, `^ WARN value captured by `last.a` is never read`, `| WARN value assigned to `last.a` is never read`, `^ WARN value captured by `a` is never read`.
- This research pass was static only; it did not execute rustc or compiletest.

# Research: sources/rust/tests/ui/closures/2229_closure_analysis/migrations/precise_no_migrations.rs

## Purpose
Exercises RFC 2229 closure capture analysis, including disjoint field capture, pattern matching captures, migration diagnostics, borrow checking, drop order, and edition-sensitive behavior. It is a positive/pass-oriented regression test. The concrete case is `precise_no_migrations.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 104 lines and is classified as `closure-2229` based on its listed path.

## Important APIs/data structures
- Declared items include struct `Foo`, implementation block `impl Drop for Foo {`, function `drop`, struct `ConstainsDropField`, function `test_precise_analysis_simple_1`, function `test_precise_analysis_simple_2`, struct `ContainsAndImplsDrop`, implementation block `impl Drop for ContainsAndImplsDrop {`, function `test_precise_analysis_parent_captured_1`, function `test_precise_analysis_parent_captured_2`, struct `S`, implementation block `impl Drop for S {`, plus 4 more declarations.
- Language surfaces exercised: closures, macros, pattern matching, lifetimes/regions, edition gates.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.
- Match or pattern constructs create partial moves, borrows, and fake reads that feed into capture and borrow checking.

## Dependencies
- Detected dependency/configuration hooks: `#![deny(rust_2021_incompatible_closure_captures)]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are upvar capture analysis, MIR fake reads, migration lints, borrow checking, drop elaboration, and edition-specific closure behavior.

## Risks
- RFC 2229 tests are sensitive to closure capture precision, fake reads, drop order, migration lint wording, edition mode, and borrow-checker span selection.
- Pattern-based captures can change when match ergonomics, partial moves, or non-exhaustive matching rules are adjusted.

## Test/build signals
- Compiletest directives present: `@ run-pass`.
- No `//~` expected-error annotations were detected in the source.
- This research pass was static only; it did not execute rustc or compiletest.

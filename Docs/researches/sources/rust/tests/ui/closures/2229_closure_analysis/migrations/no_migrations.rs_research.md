# Research: sources/rust/tests/ui/closures/2229_closure_analysis/migrations/no_migrations.rs

## Purpose
Exercises RFC 2229 closure capture analysis, including disjoint field capture, pattern matching captures, migration diagnostics, borrow checking, drop order, and edition-sensitive behavior. It is a positive/pass-oriented regression test. The concrete case is `no_migrations.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 81 lines and is classified as `closure-2229` based on its listed path.

## Important APIs/data structures
- Declared items include function `test1_only_copy_types`, function `test2_only_copy_types_move_closure`, function `test3_only_copy_types_move_closure`, function `test4_insignificant_drop_non_drop_aggregate`, struct `Foo`, implementation block `impl Drop for Foo {`, function `drop`, function `test5_significant_drop_non_drop_aggregate`, function `main`.
- Language surfaces exercised: `as` casts, closures, macros, pattern matching, lifetimes/regions, edition gates.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.
- Cast expressions force rustc to validate source and target types, including primitive categories, pointer width, metadata, and region constraints.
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

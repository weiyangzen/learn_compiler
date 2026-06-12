# Research: sources/rust/tests/ui/closures/2229_closure_analysis/preserve_field_drop_order2.rs

## Purpose
Exercises RFC 2229 closure capture analysis, including disjoint field capture, pattern matching captures, migration diagnostics, borrow checking, drop order, and edition-sensitive behavior. It is a positive/pass-oriented regression test. The file uses compiletest revisions to compare multiple configurations. The concrete case is `preserve_field_drop_order2.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 58 lines and is classified as `closure-2229` based on its listed path.

## Important APIs/data structures
- Declared items include struct `Dropable`, implementation block `impl Drop for Dropable {`, function `drop`, struct `A`, struct `B`, struct `R`, function `main`.
- Language surfaces exercised: closures, macros, pattern matching, lifetimes/regions, edition gates.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.
- Match or pattern constructs create partial moves, borrows, and fake reads that feed into capture and borrow checking.

## Dependencies
- Detected dependency/configuration hooks: `@ revisions: twenty_eighteen twenty_twentyone`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- Compiletest revisions run the same source under multiple flag sets and compare per-revision annotations.
- The main rustc integration points are upvar capture analysis, MIR fake reads, migration lints, borrow checking, drop elaboration, and edition-specific closure behavior.

## Risks
- RFC 2229 tests are sensitive to closure capture precision, fake reads, drop order, migration lint wording, edition mode, and borrow-checker span selection.
- Pattern-based captures can change when match ergonomics, partial moves, or non-exhaustive matching rules are adjusted.

## Test/build signals
- Compiletest directives present: `@ run-pass`; `@ check-run-results`; `@ revisions: twenty_eighteen twenty_twentyone`; `@ [twenty_eighteen] edition: 2018`; `@ [twenty_twentyone] edition: 2021`.
- No `//~` expected-error annotations were detected in the source.
- This research pass was static only; it did not execute rustc or compiletest.

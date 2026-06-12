# Research: sources/rust/tests/ui/closures/2229_closure_analysis/repr_packed.rs

## Purpose
Exercises RFC 2229 closure capture analysis, including disjoint field capture, pattern matching captures, migration diagnostics, borrow checking, drop order, and edition-sensitive behavior. It is primarily a diagnostic/negative regression test. The concrete case is `repr_packed.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 104 lines and is classified as `closure-2229` based on its listed path.

## Important APIs/data structures
- Declared items include function `test_alignment_not_affected`, struct `Foo`, function `test_alignment_affected`, function `test_truncation_when_ref_and_move`, function `main`.
- Language surfaces exercised: `as` casts, closures, macros, pattern matching, generic parameters, lifetimes/regions, edition gates.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.
- Cast expressions force rustc to validate source and target types, including primitive categories, pointer width, metadata, and region constraints.
- Match or pattern constructs create partial moves, borrows, and fake reads that feed into capture and borrow checking.

## Dependencies
- Detected dependency/configuration hooks: `@ edition:2021`; `#![feature(rustc_attrs)]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are upvar capture analysis, MIR fake reads, migration lints, borrow checking, drop elaboration, and edition-specific closure behavior.

## Risks
- RFC 2229 tests are sensitive to closure capture precision, fake reads, drop order, migration lint wording, edition mode, and borrow-checker span selection.
- Pattern-based captures can change when match ergonomics, partial moves, or non-exhaustive matching rules are adjusted.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ edition:2021`.
- Expected diagnostic annotations: 26; representative annotations include `^ ERROR: attributes on expressions are experimental`, `| NOTE: see issue #15701 <https://github.com/rust-lang/rust/issues/15701>`, `| NOTE: this compiler was built on YYYY-MM-DD; consider upgrading it if it is out of date`, `^ ERROR: First Pass analysis includes:`, `| ERROR: Min Capture analysis includes:`.
- This research pass was static only; it did not execute rustc or compiletest.

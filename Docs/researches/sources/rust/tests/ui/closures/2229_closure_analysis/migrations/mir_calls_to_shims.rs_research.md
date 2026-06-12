# Research: sources/rust/tests/ui/closures/2229_closure_analysis/migrations/mir_calls_to_shims.rs

## Purpose
Exercises RFC 2229 closure capture analysis, including disjoint field capture, pattern matching captures, migration diagnostics, borrow checking, drop order, and edition-sensitive behavior. It is primarily a diagnostic/negative regression test. The concrete case is `mir_calls_to_shims.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 50 lines and is classified as `closure-2229` based on its listed path.

## Important APIs/data structures
- Declared items include function `foo_diverges`, function `assert_panics`, function `test_fn_ptr_panic`, function `main`.
- Language surfaces exercised: `as` casts, closures, macros, pattern matching, generic parameters, edition gates, target cfgs.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.
- Cast expressions force rustc to validate source and target types, including primitive categories, pointer width, metadata, and region constraints.
- Match or pattern constructs create partial moves, borrows, and fake reads that feed into capture and borrow checking.

## Dependencies
- Detected dependency/configuration hooks: `@ edition:2015..2021`; `#![deny(rust_2021_incompatible_closure_captures)]`; `#![feature(fn_traits)]`; `#![feature(never_type)]`; `use std::panic`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are upvar capture analysis, MIR fake reads, migration lints, borrow checking, drop elaboration, and edition-specific closure behavior.

## Risks
- RFC 2229 tests are sensitive to closure capture precision, fake reads, drop order, migration lint wording, edition mode, and borrow-checker span selection.
- Pattern-based captures can change when match ergonomics, partial moves, or non-exhaustive matching rules are adjusted.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ edition:2015..2021`; `@ run-rustfix`; `@ needs-unwind`.
- Expected diagnostic annotations: 7; representative annotations include `^ NOTE: the lint level is defined here`, `^ ERROR: changes to closure capture in Rust 2021 will affect which traits the closure implements [rust_2021_incompatible_closure_captures]`, `| NOTE: in Rust 2018, this closure implements `UnwindSafe``, `| NOTE: in Rust 2018, this closure implements `RefUnwindSafe``, `| NOTE: for more information, see`.
- Rustfix applicability or suggestion output is part of the expected test signal.
- This research pass was static only; it did not execute rustc or compiletest.

# Research: sources/rust/tests/ui/cfg/conditional-compile.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is a positive/pass-oriented regression test. The concrete case is `conditional-compile.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 156 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include static/const `b`, module `rustrt`, function `FALSE`, type alias `t`, enum `tg`, struct `r`, function `r`, module `m`, function `f`, function `main`, function `test_in_fn_ctxt`, static/const `i`, plus 6 more declarations.
- Language surfaces exercised: `as` casts, trait objects, cfg attributes, macros, pattern matching, assertions, lifetimes/regions, target cfgs.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.
- Cast expressions force rustc to validate source and target types, including primitive categories, pointer width, metadata, and region constraints.
- Match or pattern constructs create partial moves, borrows, and fake reads that feed into capture and borrow checking.

## Dependencies
- Detected dependency/configuration hooks: `#![allow(dead_code)]`; `#![allow(non_upper_case_globals)]`; `#![allow(non_camel_case_types)]`; `#![allow(improper_ctypes)]`; `#[cfg(false)]`; `use flippity`; `use flippity_foo`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.
- Target-specific assertions may need compiletest filters or revisions to remain stable across hosts.

## Test/build signals
- Compiletest directives present: `@ run-pass`; `@ reference: cfg.attr.allowed-positions`.
- No `//~` expected-error annotations were detected in the source.
- Runtime assertions are part of the pass signal when the file is run.
- This research pass was static only; it did not execute rustc or compiletest.

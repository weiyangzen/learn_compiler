# Research: sources/rust/tests/ui/cfg/reserved-macro-names-rename.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is primarily a diagnostic/negative regression test. The concrete case is `reserved-macro-names-rename.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 29 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include module `a`, module `b`, module `c`, module `d`, module `e`.
- Language surfaces exercised: `as` casts, cfg attributes, edition gates.

## Control flow
- The file is mainly declarative or diagnostic-driven, so compiler parsing, expansion, type checking, and lint passes are the effective control flow.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.
- Cast expressions force rustc to validate source and target types, including primitive categories, pointer width, metadata, and region constraints.

## Dependencies
- Detected dependency/configuration hooks: `#![crate_type = "lib"]`; `use ignore as cfg`; `use cfg_attr as cfg`; `use cfg as cfg`; `use inline as cfg_attr`; `use not_found as cfg; // trigger "unresolved import", not "cfg reserved".`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@edition:2018`.
- Expected diagnostic annotations: 5; representative annotations include `^ERROR name `cfg` is reserved in attribute namespace`, `^ERROR `cfg` is ambiguous`, `^ERROR name `cfg_attr` is reserved in attribute namespace`, `^ ERROR unresolved import `not_found``.
- This research pass was static only; it did not execute rustc or compiletest.

# Research: sources/rust/tests/ui/cfg/assume-incomplete-release/auxiliary/ver-cfg-rel.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It acts as an auxiliary crate or fixture compiled for another UI test. The concrete case is `ver-cfg-rel.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 51 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include static/const `VERSION_NUMBER`, struct `Version`, function `parse_version`, function `ver_cfg_rel`.
- Language surfaces exercised: `as` casts, cfg attributes, macros, pattern matching, generic parameters, target cfgs.

## Control flow
- The file is organized around helper functions `parse_version`, `ver_cfg_rel`.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.
- Cast expressions force rustc to validate source and target types, including primitive categories, pointer width, metadata, and region constraints.
- Match or pattern constructs create partial moves, borrows, and fake reads that feed into capture and borrow checking.

## Dependencies
- Detected dependency/configuration hooks: `extern crate proc_macro`; `use proc_macro::{TokenStream, TokenTree as Tt}`; `use std::str::FromStr`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The file is intended to compile as an auxiliary crate for another UI test rather than as a standalone diagnostic test.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.
- Target-specific assertions may need compiletest filters or revisions to remain stable across hosts.

## Test/build signals
- No explicit compiletest directive was found; default UI-test compilation and expected-stderr comparison likely define the signal.
- No `//~` expected-error annotations were detected in the source.
- This research pass was static only; it did not execute rustc or compiletest.

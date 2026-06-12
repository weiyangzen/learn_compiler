# Research: sources/rust/tests/ui/cfg/crt-static-with-target-features-works.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is primarily a diagnostic/negative regression test. The concrete case is `crt-static-with-target-features-works.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 24 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include macro `compile_error`.
- Language surfaces exercised: cfg attributes, macros, target cfgs.

## Control flow
- The file is mainly declarative or diagnostic-driven, so compiler parsing, expansion, type checking, and lint passes are the effective control flow.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.

## Dependencies
- Detected dependency/configuration hooks: `@ compile-flags: --target=x86_64-unknown-linux-gnu`; `@ compile-flags: -Ctarget-feature=+crt-static,+avx2`; `#![crate_type = "rlib"]`; `#![feature(no_core, rustc_attrs, lang_items)]`; `extern crate minicore`; `use minicore::*`; `#[cfg(target_feature = "avx2")]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.
- Target-specific assertions may need compiletest filters or revisions to remain stable across hosts.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ add-minicore`; `@ needs-llvm-components: x86`; `@ compile-flags: --target=x86_64-unknown-linux-gnu`; `@ compile-flags: -Ctarget-feature=+crt-static,+avx2`.
- Expected diagnostic annotations: 1; representative annotations include `^ ERROR: +avx2`.
- This research pass was static only; it did not execute rustc or compiletest.

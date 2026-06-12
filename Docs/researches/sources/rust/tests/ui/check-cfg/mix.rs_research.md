# Research: sources/rust/tests/ui/check-cfg/mix.rs

## Purpose
Exercises the unexpected_cfgs/check-cfg validation path, including accepted cfg names, accepted values, lint levels, command-line declarations, and target JSON supplied values. It is a positive/pass-oriented regression test. The concrete case is `mix.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 80 lines and is classified as `check-cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `do_windows_stuff`, function `no_feature`, function `use_foo`, function `use_bar`, function `use_zebra`, function `do_test`, function `do_test_foo`, function `test_cfg_macro`, function `main`.
- Language surfaces exercised: closures, cfg attributes, macros, check-cfg declarations.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.

## Dependencies
- Detected dependency/configuration hooks: `@ compile-flags: --cfg feature="bar" --cfg unknown_name`; `@ compile-flags: --check-cfg=cfg(feature,values("foo"))`; `#[cfg(windows)]`; `#[cfg(widnows)]`; `#[cfg(feature)]`; `#[cfg(feature = "foo")]`; `#[cfg(feature = "bar")]`; `#[cfg(feature = "zebra")]`; `#[cfg_attr(uu, unix)]`; `#[cfg_attr(feature = "foo", no_mangle)]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are `--check-cfg` parsing, the `unexpected_cfgs` lint, well-known cfg registration, Cargo cfg conventions, and target JSON cfg derivation.

## Risks
- Check-cfg diagnostics depend on the set of well-known cfg names/values and lint wording, both of which evolve with rustc target and Cargo integration.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ check-pass`; `@ no-auto-check-cfg`; `@ compile-flags: --cfg feature="bar" --cfg unknown_name`; `@ compile-flags: --check-cfg=cfg(feature,values("foo"))`.
- Expected diagnostic annotations: 26; representative annotations include `^ WARNING unexpected `cfg` condition name`, `^ WARNING unexpected `cfg` condition value`, `| WARNING unexpected `cfg` condition name`, `| WARNING unexpected `cfg` condition value`.
- This research pass was static only; it did not execute rustc or compiletest.

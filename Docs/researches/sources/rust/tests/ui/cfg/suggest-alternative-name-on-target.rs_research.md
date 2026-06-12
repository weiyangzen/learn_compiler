# Research: sources/rust/tests/ui/cfg/suggest-alternative-name-on-target.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is primarily a diagnostic/negative regression test. The concrete case is `suggest-alternative-name-on-target.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 39 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include struct `A`, struct `B`, struct `C`, struct `D`, struct `E`, function `main`.
- Language surfaces exercised: closures, cfg attributes, check-cfg declarations, target cfgs.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.
- Closure bodies are type-checked after expected-type and capture analysis determine parameter, capture, and call-trait obligations.

## Dependencies
- Detected dependency/configuration hooks: `#![deny(unexpected_cfgs)]`; `#[cfg(target_abi = "arm")]`; `#[cfg(target_arch = "gnu")]`; `#[cfg(target_env = "openbsd")]`; `#[cfg(target_os = "eabi")]`; `#[cfg(target_abi = "windows")]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.
- Target-specific assertions may need compiletest filters or revisions to remain stable across hosts.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- No explicit compiletest directive was found; default UI-test compilation and expected-stderr comparison likely define the signal.
- Expected diagnostic annotations: 17; representative annotations include `^ NOTE lint level is defined here`, `^ ERROR unexpected `cfg` condition value:`, `| NOTE see <https://doc.rust-lang.org`, `| HELP `arm` is an expected value for `target_arch``, `| HELP `gnu` is an expected value for `target_env``.
- This research pass was static only; it did not execute rustc or compiletest.

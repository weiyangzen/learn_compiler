# Research: sources/rust/tests/ui/cfg/path-kw-as-cfg-pred.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is primarily a diagnostic/negative regression test. The concrete case is `path-kw-as-cfg-pred.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 131 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include macro `foo`, module `_cfg_dollar_crate`, module `_cfg_attr_dollar_crate`, module `_cfg_attr_true_cfg_crate`, module `_cfg_crate`, module `_cfg_super`, module `_cfg_self_lower`, module `_cfg_self_upper`, module `_cfg_attr_crate`, module `_cfg_attr_super`, module `_cfg_attr_self_lower`, module `_cfg_attr_self_upper`, plus 6 more declarations.
- Language surfaces exercised: cfg attributes, macros, edition gates, check-cfg declarations.

## Control flow
- The file is mainly declarative or diagnostic-driven, so compiler parsing, expansion, type checking, and lint passes are the effective control flow.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.

## Dependencies
- Detected dependency/configuration hooks: `@ edition: 2024`; `#![allow(unexpected_cfgs)]`; `#[cfg($crate)] //~ ERROR malformed `cfg` attribute input`; `#[cfg_attr($crate, path = "foo")] //~ ERROR malformed `cfg_attr` attribute input`; `#[cfg_attr(true, cfg($crate))] //~ ERROR malformed `cfg` attribute input`; `#[cfg(crate)] //~ ERROR malformed `cfg` attribute input`; `#[cfg(super)] //~ ERROR malformed `cfg` attribute input`; `#[cfg(self)] //~ ERROR malformed `cfg` attribute input`; `#[cfg(Self)] //~ ERROR malformed `cfg` attribute input`; `#[cfg_attr(crate, path = "foo")] //~ ERROR malformed `cfg_attr` attribute input`; `#[cfg_attr(super, path = "foo")] //~ ERROR malformed `cfg_attr` attribute input`; `#[cfg_attr(self, path = "foo")] //~ ERROR malformed `cfg_attr` attribute input`; plus 4 more.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ edition: 2024`; `@ reference: cfg.attr.syntax`; `@ reference: cfg.cfg_attr.syntax`.
- Expected diagnostic annotations: 64; representative annotations include `ERROR malformed `cfg` attribute input`, `ERROR malformed `cfg_attr` attribute input`, `ERROR malformed `cfg` macro input`, `ERROR expected identifier, found keyword`, `ERROR expected identifier, found reserved keyword `priv``.
- This research pass was static only; it did not execute rustc or compiletest.

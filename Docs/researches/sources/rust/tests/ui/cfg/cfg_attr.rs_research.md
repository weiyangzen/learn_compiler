# Research: sources/rust/tests/ui/cfg/cfg_attr.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is a positive/pass-oriented regression test. The concrete case is `cfg_attr.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 54 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include struct `NotDebugable`, struct `Set1`, struct `Notset`, struct `NotNotset`, struct `NotSet1`, struct `AllSet1Set2`, struct `AllSet1Notset`, struct `AnySet1Notset`, struct `AnyNotsetNotset2`, struct `Complex`, struct `ComplexNot`, struct `KeyValue`, plus 2 more declarations.
- Language surfaces exercised: cfg attributes, generic parameters, check-cfg declarations, target cfgs.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.

## Dependencies
- Detected dependency/configuration hooks: `@ compile-flags:--cfg set1 --cfg set2`; `#![allow(dead_code, unexpected_cfgs)]`; `use std::fmt::Debug`; `#[cfg_attr(set1, derive(Debug))]`; `#[cfg_attr(notset, derive(Debug))]`; `#[cfg_attr(not(notset), derive(Debug))]`; `#[cfg_attr(not(set1), derive(Debug))]`; `#[cfg_attr(all(set1, set2), derive(Debug))]`; `#[cfg_attr(all(set1, notset), derive(Debug))]`; `#[cfg_attr(any(set1, notset), derive(Debug))]`; `#[cfg_attr(any(notset, notset2), derive(Debug))]`; `#[cfg_attr(all(not(notset), any(set1, notset)), derive(Debug))]`; plus 2 more.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.
- Target-specific assertions may need compiletest filters or revisions to remain stable across hosts.

## Test/build signals
- Compiletest directives present: `@ run-pass`; `@ compile-flags:--cfg set1 --cfg set2`; `@ reference: cfg.cfg_attr.intro`; `@ reference: cfg.cfg_attr.syntax`.
- No `//~` expected-error annotations were detected in the source.
- This research pass was static only; it did not execute rustc or compiletest.

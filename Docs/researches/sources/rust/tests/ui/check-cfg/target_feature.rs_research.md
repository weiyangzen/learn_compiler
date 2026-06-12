# Research: sources/rust/tests/ui/check-cfg/target_feature.rs

## Purpose
Exercises the unexpected_cfgs/check-cfg validation path, including accepted cfg names, accepted values, lint levels, command-line declarations, and target JSON supplied values. It is a positive/pass-oriented regression test. The concrete case is `target_feature.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 18 lines and is classified as `check-cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `main`.
- Language surfaces exercised: `as` casts, cfg attributes, macros, check-cfg declarations, target cfgs.

## Control flow
- `main` is the compiletest entry point and drives the relevant expressions, casts, cfg-gated items, or closure calls directly.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.
- Cast expressions force rustc to validate source and target types, including primitive categories, pointer width, metadata, and region constraints.

## Dependencies
- Detected dependency/configuration hooks: `// This test prints all the possible values for the `target_feature` cfg`; `// to the `target_feature` cfg in the compiler.`; `@ compile-flags: --check-cfg=cfg() -Zcheck-cfg-all-expected`; `cfg!(target_feature = "_UNEXPECTED_VALUE");`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are `--check-cfg` parsing, the `unexpected_cfgs` lint, well-known cfg registration, Cargo cfg conventions, and target JSON cfg derivation.

## Risks
- Check-cfg diagnostics depend on the set of well-known cfg names/values and lint wording, both of which evolve with rustc target and Cargo integration.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- Compiletest directives present: `@ check-pass`; `@ no-auto-check-cfg`; `@ compile-flags: --check-cfg=cfg() -Zcheck-cfg-all-expected`; `@ normalize-stderr: "`, `" -> "`\n`"`.
- Expected diagnostic annotations: 1; representative annotations include `^ WARNING unexpected `cfg` condition value`.
- This research pass was static only; it did not execute rustc or compiletest.

# Research: sources/rust/tests/ui/check-cfg/auxiliary/cfg_macro.rs

## Purpose
Exercises the unexpected_cfgs/check-cfg validation path, including accepted cfg names, accepted values, lint levels, command-line declarations, and target JSON supplied values. It acts as an auxiliary crate or fixture compiled for another UI test. The concrete case is `cfg_macro.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 27 lines and is classified as `check-cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `my_lib_func`, macro `my_lib_macro`, macro `my_lib_macro_value`, macro `my_lib_macro_feature`.
- Language surfaces exercised: cfg attributes, macros, target cfgs.

## Control flow
- The file is organized around helper functions `my_lib_func`.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.

## Dependencies
- Detected dependency/configuration hooks: `#[cfg(my_lib_cfg)]`; `#[cfg(panic = "UNEXPECTED_VALUE")]`; `#[cfg(feature = "UNEXPECTED_FEATURE")]`.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The file is intended to compile as an auxiliary crate for another UI test rather than as a standalone diagnostic test.
- The main rustc integration points are `--check-cfg` parsing, the `unexpected_cfgs` lint, well-known cfg registration, Cargo cfg conventions, and target JSON cfg derivation.

## Risks
- Check-cfg diagnostics depend on the set of well-known cfg names/values and lint wording, both of which evolve with rustc target and Cargo integration.

## Test/build signals
- No explicit compiletest directive was found; default UI-test compilation and expected-stderr comparison likely define the signal.
- No `//~` expected-error annotations were detected in the source.
- This research pass was static only; it did not execute rustc or compiletest.

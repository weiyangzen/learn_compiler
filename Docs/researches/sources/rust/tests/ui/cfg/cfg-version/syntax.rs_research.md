# Research: sources/rust/tests/ui/cfg/cfg-version/syntax.rs

## Purpose
Exercises conditional compilation handling through cfg attributes, cfg_attr, command-line cfg predicates, target cfgs, and recovery diagnostics. It is primarily a diagnostic/negative regression test. The concrete case is `syntax.rs`, so the report should be read as coverage for that named regression or language corner case.
The source has 152 lines and is classified as `cfg` based on its listed path.

## Important APIs/data structures
- Declared items include function `not_a_string_literal_simple`, function `not_a_string_literal_semver_like`, function `not_a_string_literal_other`, function `multiple_version_literals`, function `key_value_form`, function `valid_major_minor_patch`, function `valid_zero_zero_zero_major_minor_patch`, function `not_numbers_or_periods`, function `complex_semver_with_metadata`, function `valid_major_minor_1`, function `valid_major_minor_2`, function `valid_major_minor_negated_smoke_test`, plus 6 more declarations.
- Language surfaces exercised: `as` casts, raw pointers, cfg attributes, macros, assertions, check-cfg declarations.

## Control flow
- The file is organized around helper functions `not_a_string_literal_simple`, `not_a_string_literal_semver_like`, `not_a_string_literal_other`, `multiple_version_literals`, `key_value_form`, `valid_major_minor_patch`, `valid_zero_zero_zero_major_minor_patch`, `not_numbers_or_periods` and additional helpers.
- Cfg evaluation removes or retains items, statements, arms, attributes, or whole crates before later compiler phases observe the remaining code.
- Cast expressions force rustc to validate source and target types, including primitive categories, pointer width, metadata, and region constraints.

## Dependencies
- Detected dependency/configuration hooks: `#![feature(cfg_version)]`; `#[cfg(version(42))]`; `#[cfg(version(1.20))]`; `#[cfg(version(false))]`; `#[cfg(version("1.43", "1.44", "1.45"))]`; `#[cfg(version = "1.43")]`; `#[cfg(version("1.43.0"))]`; `#[cfg(version("0.0.0"))]`; `#[cfg(version("foo"))]`; `#[cfg(version("1.20.0-stable"))]`; `#[cfg(version("1.0"))]`; `#[cfg(version("1.43"))]`; plus 4 more.

## Integration points
- Rust compiletest discovers this file under `tests/ui` and interprets its comments as test directives and expected diagnostics.
- The main rustc integration points are cfg predicate parsing, attribute expansion, target cfg population, and recovery diagnostics for inactive code.

## Risks
- Conditional compilation tests are sensitive to target triples, command-line cfg injection, cfg_attr expansion order, and diagnostics recovery after cfg-stripped syntax.
- Expected-error annotations couple the test to diagnostic span placement and message categorization.

## Test/build signals
- No explicit compiletest directive was found; default UI-test compilation and expected-stderr comparison likely define the signal.
- Expected diagnostic annotations: 28; representative annotations include `^ ERROR expected a version literal`, `^ ERROR expected single version literal`, `^ WARN unexpected `cfg` condition name: `version``, `^ WARN unknown version literal format, assuming it refers to a future version`, `ERROR cannot find function`.
- Runtime assertions are part of the pass signal when the file is run.
- This research pass was static only; it did not execute rustc or compiletest.

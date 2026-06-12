# Research: sources/rust/src/tools/tidy/src/features/version/tests.rs

## Purpose

This file tests the `Version` parser, ordering, and formatting used by tidy's feature stabilization checks.

## Important APIs and Data Structures

The tests use `Version::Explicit { parts }`, `str::parse::<Version>()`, comparison operators, `to_string`, and formatted alignment through `Display`.

## Control Flow

`test_try_from_invalid_version` asserts that empty, nonnumeric, partial, malformed, and four-part versions fail. `test_try_from_single` checks successful parsing of three-part versions. `test_compare` verifies numeric ordering across major, minor, and patch differences. `test_to_string` checks display output and formatter padding.

## Dependencies

The module imports `super::*` from `features::version`. It uses standard Rust test assertions only.

## Integration Points

These tests protect `features.rs` release-version validation, especially checks comparing feature `since` values with `src/version`.

## Risks

The test file does not currently cover parsing `CURRENT_RUSTC_VERSION` or displaying `CurrentPlaceholder`, even though release-channel logic depends on that variant.

## Test and Build Signals

Run tidy crate unit tests or specifically `cargo test -p tidy features::version`. Failures point to parsing or ordering regressions that can cause false tidy release errors.

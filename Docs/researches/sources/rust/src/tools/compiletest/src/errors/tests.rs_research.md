# Research: sources/rust/src/tools/compiletest/src/errors/tests.rs

## Purpose

This file unit-tests revision filtering in expected diagnostic annotations parsed by `errors.rs`.

## Important APIs and Data Structures

- It calls `parse_expected()` directly.
- It uses annotation strings with comma-separated revision filters, including a hyphenated revision name.

## Control Flow

The test builds two annotation lines and asserts that `parse_expected()` returns `Some` for matching revisions.

## Dependencies

The file depends on private parent module items through `use super::*` and Rust's test harness.

## Integration Points

It protects `load_errors()` behavior for revisioned UI tests, especially `//[rev1,rev2]~` syntax.

## Risks

Coverage is narrow and does not test non-matching revisions, no-revision panic behavior, follow annotations, or line adjustment.

## Test and Build Signals

The test passing confirms expected-error revision filters accept alphanumeric and hyphenated revision names.

# Research: sources/rust/library/compiler-builtins/crates/symbol-check/tests/input/good_lib.rs

## Purpose

This no_std Rust fixture provides a simple exported symbol for positive and visibility-negative symbol-check tests.

## Important APIs/Data Structures

It exports `#[unsafe(no_mangle)] pub fn good() {}`.

## Control Flow

Compiled as an rlib, it should pass core/duplicate/stack checks. With visibility checking enabled on non-Windows targets, it intentionally exposes a visible global and should fail that specific check.

## Dependencies

Dependencies are only rustc no_std code generation.

## Integration Points

It integrates with `test_good_lib` and `test_visible_symbols` in the symbol-check integration suite.

## Risks

Visibility behavior differs by object format, so Windows tests skip the visibility assertion.

## Test/Build Signals

Expected signals are pass with `--no-visibility` and failure mentioning one visible symbol when visibility checking is enabled on supported formats.

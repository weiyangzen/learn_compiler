# Research: sources/rust-clippy/clippy_lints/src/methods/path_ends_with_ext.rs

## Purpose
Flags `Path::ends_with` checks used to test file extensions, encouraging `extension()` comparisons instead.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, taking the call, receiver, argument, and method span context. It uses path/string literal information to detect extension-like suffix checks.

## Control Flow
The check verifies the argument resembles an extension suffix and that the receiver context is path-like. It then builds a replacement expression that compares `extension()` with the desired extension value.

## Dependencies
Uses diagnostics, snippets with applicability, HIR expressions, and source text helpers. It integrates with type information supplied by the method call visitor.

## Integration Points
Emits `PATH_ENDS_WITH_EXT` from the parent methods lint module. It is intended to run only once a candidate `ends_with` method call has been selected.

## Risks
Extension semantics differ from suffix semantics, especially for multi-component paths or filenames ending with matching text that is not an extension.

## Test/Build Signals
Tests should include simple extensions, leading-dot variants, path suffixes that are not extensions, non-literal arguments, and suggestion applicability.

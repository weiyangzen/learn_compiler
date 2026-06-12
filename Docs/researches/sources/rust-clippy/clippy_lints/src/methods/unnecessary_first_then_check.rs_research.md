# Research: sources/rust-clippy/clippy_lints/src/methods/unnecessary_first_then_check.rs

## Purpose
Detects `slice.first().is_some()` and `slice.first().is_none()` used only to check emptiness.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, receiving spans for the option check, the `first` call, the original slice receiver, and whether the check is `is_some`.

## Control Flow
The check verifies that the original receiver is a slice. It then uses source text for the chained calls and suggests `!slice.is_empty()` for `is_some` or `is_empty()` for `is_none`.

## Dependencies
Uses adjusted type inspection, HIR method-call spans, source text extraction, and `span_lint_and_sugg`.

## Integration Points
Emits `UNNECESSARY_FIRST_THEN_CHECK`; the parent method pass identifies the `first().is_some/is_none` chain.

## Risks
Source text must be available for machine-applicable suggestions. The lint is limited to slices to avoid changing semantics for custom `first` methods.

## Test/Build Signals
Tests should include slice references, arrays coerced to slices, vectors if adjusted as slices, custom `first`, `is_some` and `is_none`.
